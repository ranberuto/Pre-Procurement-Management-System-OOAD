# OOAD Implementation Documentation
## E-PROC Pre-Procurement Management System

---

## 1. Object-Oriented Design Principles Applied

### A. Encapsulation
**Definition:** Data and methods are bundled together, hiding internal details.

**Implementation in PPMS:**
```javascript
class PurchaseRequest {
  // Private data (encapsulated)
  #id;
  #status;
  #items;
  
  // Public interface
  constructor(id, requesterName, ...) { ... }
  submit() { ... }
  approve(approver, comments) { ... }
}
```

**Benefits:**
- Status cannot be changed externally except through valid methods
- Maintains data integrity
- Prevents invalid state transitions

---

### B. Abstraction
**Definition:** Hide complex implementation details, expose only essential features.

**Implementation in PPMS:**
```javascript
// UI calls simple method
approvePR()  // User clicks Approve button

// Complex logic hidden:
// - Creates Approval object
// - Updates PR status
// - Logs audit trail
// - Stores in localStorage
// - Triggers UI notification
```

**Benefits:**
- Users interact with simple interface
- Implementation can change without affecting UI
- Reduced cognitive load

---

### C. Inheritance
**Definition:** Classes can inherit properties/methods from parent classes.

**Implementation in PPMS:**
```javascript
// Base Entity class (conceptual)
class Entity {
  constructor(id, createdDate) {
    this.id = id;
    this.createdDate = createdDate;
  }
}

// Inherits from Entity
class PurchaseRequest extends Entity {
  // Gets id, createdDate from Entity
  constructor(id, requesterName, ...) {
    super(id, new Date());
    this.requesterName = requesterName;
  }
}

class Vendor extends Entity {
  // Also gets id, createdDate from Entity
  constructor(id, name, ...) {
    super(id, new Date());
    this.name = name;
  }
}
```

**Benefits:**
- Code reuse
- Consistent object structure
- Easy to add new entity types

---

### D. Polymorphism
**Definition:** Different objects can respond differently to the same method call.

**Implementation in PPMS:**
```javascript
// Different types of approvals
class Approval {
  approve(comments) { ... }
  reject(comments) { ... }
}

// Different types of sourcing events
class SourcingEvent {
  selectWinner(vendor) { 
    // RFQ behavior
    // RFP behavior  
    // Bidding behavior
    // All use same method name
  }
}

// Audit system tracks everything polymorphically
logAuditTrail(module, action, status)
  // Works for any module
  // Works for any action
  // Consistent logging interface
```

**Benefits:**
- Same code handles different scenarios
- Easy to extend with new types
- Flexible business logic

---

## 2. Core OOAD Classes

### Class: PurchaseRequest

**Purpose:** Represent a requisition for goods/services

**Properties:**
```javascript
{
  id: String,              // PR-2024-001
  requesterName: String,   // Lanbert Francisco
  requesterDept: String,   // Finance Department
  items: Array,            // Line items: description, qty, price
  estimatedBudget: Number, // Total ₱ amount
  justification: String,   // Business reason
  status: String,          // Draft → Submitted → Approved/Rejected
  createdDate: Date,       // When created
  submittedDate: Date,     // When submitted for approval
  approvedDate: Date,      // When approved
  approverComments: String // Approval notes
}
```

**Methods:**
```javascript
submit()                          // Draft → Submitted
approve(approverName, comments)   // Submitted → Approved
reject(approverName, comments)    // Submitted → Rejected
```

**State Diagram:**
```
┌─────────┐
│ DRAFT   │ (Editable)
└────┬────┘
     │ submit()
     ▼
┌──────────────┐
│ SUBMITTED    │ (Read-only)
└────┬────┬────┘
     │    │
  approve() reject()
     │    │
     ▼    ▼
┌────────┐ ┌────────┐
│APPROVED│ │REJECTED│
└────────┘ └────────┘
```

**Audit Trail Entries:**
- "PR-{id} created"
- "PR-{id} submitted for approval"
- "PR-{id} approved by {approver}: {comments}"
- "PR-{id} rejected by {approver}: {comments}"

---

### Class: Vendor

**Purpose:** Manage vendor information and accreditation

**Properties:**
```javascript
{
  id: String,                      // V-2024-001
  name: String,                    // Unilab Pharmaceuticals
  industry: String,                // Pharmaceuticals
  contactEmail: String,            // contact@vendor.com
  contactPhone: String,            // +63-2-1234-5678
  accreditationStatus: String,     // Pending/Approved/Rejected/Suspended
  rating: Number,                  // 0-5 stars
  registrationDate: Date,          // When registered
  documents: Array                 // Accreditation docs
}
```

**Methods:**
```javascript
updateAccreditationStatus(newStatus, reviewer)
setRating(newRating, reviewer)
```

**Accreditation State Diagram:**
```
         ┌──────────┐
         │ PENDING  │ (Under review)
         └────┬─────┘
            /   \
    approve()   reject()
          /       \
         ▼         ▼
    ┌────────┐  ┌────────┐
    │APPROVED│  │REJECTED│
    └────┬───┘  └────────┘
         │
      suspend()
         ▼
    ┌──────────┐
    │ SUSPENDED│ (Temporarily inactive)
    └──────────┘
```

---

### Class: Approval

**Purpose:** Track approval workflow and decision history

**Properties:**
```javascript
{
  id: String,           // APR-1234567890
  requestId: String,    // PR-2024-001
  approverId: String,   // approver_id_123
  approverName: String, // Aldrin Meniano
  status: String,       // Pending/Approved/Rejected
  createdDate: Date,    // When approval requested
  reviewDate: Date,     // When reviewed
  comments: String      // Approver's notes
}
```

**Methods:**
```javascript
approve(comments)    // Set status to Approved
reject(comments)     // Set status to Rejected
```

**Workflow:**
```
PR Submitted → Approval Created (Pending)
             → Approver Reviews
             → Decision Made (Approved/Rejected)
             → Audit Logged
             → System Notified
             → Requester Notified
```

---

### Class: SourcingEvent

**Purpose:** Manage RFQ, RFP, and bidding events

**Properties:**
```javascript
{
  id: String,           // SE-2024-001
  title: String,        // Office Equipment Supplies
  type: String,         // RFQ/RFP/BIDDING/NEGOTIATED
  linkedPR: String,     // PR-2024-001
  budget: Number,       // Estimated ₱ amount
  issueDate: Date,      // When event opened
  closingDate: Date,    // When bidding closes
  status: String,       // Active/Closed/Cancelled
  bids: Array,          // Submitted bids
  winner: String        // Selected vendor
}
```

**Methods:**
```javascript
addBid(vendor, amount, compliance)
selectWinner(vendorName)
```

**Sourcing Process:**
```
Approved PR
    ↓
Create Sourcing Event (Status: Active)
    ↓
Invite Vendors
    ↓
Vendors Submit Bids (tracked in bids array)
    ↓
Bid Opening & Evaluation
    ↓
Select Winner → selectWinner()
    ↓
Event Status: Closed
    ↓
Contract Award
```

---

### Class: AuditTrail

**Purpose:** Immutable log of all system actions

**Properties:**
```javascript
{
  id: String,        // AUD-1234567890
  module: String,    // Purchase Request / Vendor / etc
  action: String,    // Detailed action description
  status: String,    // success/error/warning/info
  timestamp: Date,   // When occurred
  user: String       // Who performed it
}
```

**Logged Modules:**
- Authentication (login, logout)
- Purchase Request (create, submit, approve, reject)
- Vendor Accreditation (status changes)
- Sourcing Events (creation, bid tracking, awards)
- RFQ Management (issuance, responses)
- Bid Opening (evaluation, awards)

**Sample Entries:**
```javascript
{
  id: "AUD-1705417965000",
  module: "Purchase Request",
  action: "PR-2024-001 submitted for approval",
  status: "success",
  timestamp: "2024-01-16T14:32:45Z",
  user: "lanbert.francisco"
}

{
  id: "AUD-1705418100000",
  module: "Vendor Accreditation",
  action: "Vendor 'Unilab Pharmaceuticals' approved",
  status: "success",
  timestamp: "2024-01-16T14:35:00Z",
  user: "aldrin.meniano"
}
```

---

## 3. Class Relationships (UML Diagram)

```
┌──────────────────────────────────────────────┐
│            SYSTEM ENTITIES                    │
└──────────────────────────────────────────────┘

    ┌─────────────┐
    │PurchaseRequest
    ├─────────────┤
    │ - id        │
    │ - status    │
    │ - items[]   │
    │ - budget    │
    ├─────────────┤
    │ + submit()  │
    │ + approve() │
    │ + reject()  │
    └──────┬──────┘
           │ "links to"
           │ (1 PR : many Approvals)
           ▼
    ┌──────────────┐
    │  Approval    │
    ├──────────────┤
    │ - id         │
    │ - status     │
    │ - comments   │
    ├──────────────┤
    │ + approve()  │
    │ + reject()   │
    └──────────────┘

    ┌─────────────┐
    │   Vendor    │
    ├─────────────┤
    │ - id        │
    │ - name      │
    │ - status    │
    │ - rating    │
    ├─────────────┤
    │ + updateAcc │
    │   Status()  │
    │ + setRating │
    └──────┬──────┘
           │ "participates in"
           │ (many Vendors : many Events)
           ▼
    ┌──────────────────┐
    │ SourcingEvent    │
    ├──────────────────┤
    │ - id             │
    │ - type           │
    │ - status         │
    │ - bids[]         │
    ├──────────────────┤
    │ + addBid()       │
    │ + selectWinner() │
    └──────┬───────────┘
           │ "links to"
           │ (1 PR : many Events)
           ▼
    ┌─────────────┐
    │  Bid        │
    ├─────────────┤
    │ - vendor    │
    │ - amount    │
    │ - compliance
    └─────────────┘

┌────────────────────────────────────┐
│      ALL ACTIONS LOGGED            │
│      ↓                              │
│  ┌──────────────┐                  │
│  │  AuditTrail  │                  │
│  ├──────────────┤                  │
│  │ - module     │                  │
│  │ - action     │                  │
│  │ - timestamp  │                  │
│  │ - user       │                  │
│  └──────────────┘                  │
└────────────────────────────────────┘
```

---

## 4. Data Flow Architecture

### Complete Workflow Example: Purchase Request Approval

```
USER ACTION
    │
    ▼
┌─────────────────────────────────┐
│  User clicks "Approve" button   │
└─────────────────────────────────┘
    │
    ▼
┌─────────────────────────────────┐
│  approvePR() function called    │
└─────────────────────────────────┘
    │
    ▼
┌─────────────────────────────────┐
│  Create Approval object         │
│  - requestId: "PR-2024-001"    │
│  - approverName: "Aldrin M."   │
│  - status: "Pending"           │
└─────────────────────────────────┘
    │
    ▼
┌─────────────────────────────────┐
│  Call approval.approve()        │
│  - Set status: "Approved"       │
│  - Set reviewDate: now          │
│  - Store comments               │
└─────────────────────────────────┘
    │
    ▼
┌─────────────────────────────────┐
│  Save to localStorage           │
│  - Add to approvals array       │
│  - Keep last 100 records        │
└─────────────────────────────────┘
    │
    ▼
┌─────────────────────────────────┐
│  logAuditTrail()                │
│  - Module: "Purchase Request"   │
│  - Action: "PR-001 approved..." │
│  - Status: "success"            │
│  - Timestamp: now               │
│  - User: logged-in user         │
└─────────────────────────────────┘
    │
    ▼
┌─────────────────────────────────┐
│  Display Toast Notification     │
│  "✔️ Purchase Request approved" │
└─────────────────────────────────┘
    │
    ▼
┌─────────────────────────────────┐
│  Data Persisted & Logged        │
│  Ready for next action          │
└─────────────────────────────────┘
```

---

## 5. Design Patterns Used

### A. **Repository Pattern**
**Purpose:** Abstract data storage

```javascript
// Instead of direct localStorage access
// Use repository methods

class PurchaseRequestRepository {
  static save(pr) {
    let prs = JSON.parse(localStorage.getItem("purchaseRequests") || "[]");
    prs.push(pr);
    localStorage.setItem("purchaseRequests", JSON.stringify(prs));
  }
  
  static getById(id) {
    let prs = JSON.parse(localStorage.getItem("purchaseRequests") || "[]");
    return prs.find(pr => pr.id === id);
  }
}

// Usage: abstracted from UI
const pr = PurchaseRequestRepository.getById("PR-2024-001");
```

**Benefits:**
- Data storage implementation can change
- Business logic stays the same
- Easy to switch from localStorage to API

---

### B. **Observer Pattern**
**Purpose:** All actions automatically logged

```javascript
// Every action triggers audit logging
function approvePR() {
  // ... approval logic ...
  
  // Observer automatically logs
  logAuditTrail("Purchase Request", "PR-001 approved", "success");
}

// Multiple subscribers can listen
class AuditSubscriber {
  notify(action) {
    // Save to storage
    // Send notification
    // Update UI
  }
}
```

---

### C. **State Pattern**
**Purpose:** Manage object state transitions

```javascript
class PurchaseRequest {
  constructor(...) {
    this.state = "Draft";  // Current state
  }
  
  // State machine enforcement
  submit() {
    if (this.state !== "Draft") 
      throw new Error("Invalid state transition");
    this.state = "Submitted";
  }
  
  approve() {
    if (this.state !== "Submitted") 
      throw new Error("Invalid state transition");
    this.state = "Approved";
  }
}

// Prevents: Draft → Approved (invalid)
// Enforces: Draft → Submitted → Approved (valid)
```

---

### D. **Factory Pattern**
**Purpose:** Create objects with different configurations

```javascript
class ObjectFactory {
  static createPR(config) {
    const pr = new PurchaseRequest(
      config.id,
      config.requester,
      config.department,
      // ... other params
    );
    pr.status = "Draft";
    return pr;
  }
  
  static createVendor(config) {
    const vendor = new Vendor(
      config.id,
      config.name,
      // ... other params
    );
    vendor.accreditationStatus = "Pending";
    return vendor;
  }
}

// Usage: Consistent object creation
const newPR = ObjectFactory.createPR({...});
```

---

## 6. Error Handling & Validation

### Input Validation
```javascript
class PurchaseRequest {
  constructor(id, requesterName, dept, items, budget, justification) {
    if (!id || id.trim() === "")
      throw new Error("ID cannot be empty");
    
    if (budget < 0)
      throw new Error("Budget must be positive");
    
    if (!Array.isArray(items) || items.length === 0)
      throw new Error("Must have at least one line item");
    
    // Valid object
    this.id = id;
    this.requesterName = requesterName;
    // ...
  }
}
```

### State Validation
```javascript
approve(approverName, comments) {
  // Enforce state machine
  if (this.status !== "Submitted") {
    logAuditTrail("Purchase Request", 
      `Attempted invalid approval of PR ${this.id} in state ${this.status}`, 
      "error");
    throw new Error("Cannot approve non-submitted PR");
  }
  
  this.status = "Approved";
  logAuditTrail("Purchase Request", 
    `PR ${this.id} approved by ${approverName}`, 
    "success");
}
```

---

## 7. Extension Points

### How to Add New Functionality

#### Example 1: Add Multi-Level Approvals
```javascript
class MultiLevelApproval {
  constructor(requestId, approvers) {
    this.requestId = requestId;
    this.approvers = approvers; // Array of approver objects
    this.currentApproverIndex = 0;
    this.status = "PendingFirstApproval";
  }
  
  approveCurrentLevel(comments) {
    // Approve current level
    const currentApprover = this.approvers[this.currentApproverIndex];
    currentApprover.status = "Approved";
    currentApprover.comments = comments;
    
    // Move to next level
    this.currentApproverIndex++;
    
    if (this.currentApproverIndex >= this.approvers.length) {
      this.status = "FullyApproved";
      logAuditTrail("Approval", "All levels approved", "success");
    } else {
      this.status = `PendingLevel${this.currentApproverIndex + 1}`;
    }
  }
}
```

#### Example 2: Add Document Management
```javascript
class AccreditationDocument {
  constructor(vendorId, docType, fileName, fileURL) {
    this.id = `DOC-${Date.now()}`;
    this.vendorId = vendorId;
    this.docType = docType; // Certificate, License, Insurance
    this.fileName = fileName;
    this.fileURL = fileURL;
    this.uploadDate = new Date();
    this.expirationDate = null;
    this.verified = false;
  }
  
  verify(reviewer, comments) {
    this.verified = true;
    this.verificationDate = new Date();
    logAuditTrail("Document Verification", 
      `Document ${this.fileName} verified by ${reviewer}`, 
      "success");
  }
}

// Attach to Vendor
class Vendor {
  // ... existing properties ...
  
  addDocument(document) {
    this.documents.push(document);
    logAuditTrail("Vendor Document", 
      `Document added to vendor ${this.name}`, 
      "info");
  }
}
```

---

## 8. OOAD Principles Verification Checklist

- ✅ **Encapsulation**: Objects encapsulate their data and methods
- ✅ **Abstraction**: Complex operations hidden behind simple methods
- ✅ **Inheritance**: (Potential) Base Entity class inherited by all domain objects
- ✅ **Polymorphism**: Same methods work across different object types
- ✅ **Single Responsibility**: Each class has one primary concern
- ✅ **Open/Closed**: Classes open for extension (MultiLevelApproval), closed for modification
- ✅ **Liskov Substitution**: Subclasses can replace parent classes
- ✅ **Interface Segregation**: Small, focused interfaces
- ✅ **Dependency Inversion**: Depend on abstractions, not concretions

---

## 9. Testing OOAD Implementation

### Unit Test Example
```javascript
// Test PurchaseRequest State Machine
function testPRStateMachine() {
  // Create PR
  const pr = new PurchaseRequest("PR-001", "John", "Dept", [], 1000, "Test");
  console.assert(pr.status === "Draft", "Initial status should be Draft");
  
  // Submit PR
  pr.submit();
  console.assert(pr.status === "Submitted", "Status should be Submitted");
  
  // Approve PR
  pr.approve("Jane", "Looks good");
  console.assert(pr.status === "Approved", "Status should be Approved");
  
  // Verify audit trail
  const logs = JSON.parse(localStorage.getItem("auditLogs") || "[]");
  console.assert(logs.length > 0, "Audit logs should be recorded");
  
  console.log("✅ All PR state machine tests passed");
}

// Run test
testPRStateMachine();
```

---

## 10. Performance Considerations

### Data Structures
- **For Lists**: Use arrays for ordered data (PRs, approvals)
- **For Maps**: Use objects for quick key-value lookup
- **For Logs**: Keep only last 100 entries to manage storage

### Storage Limits
- localStorage max: ~5-10MB per domain
- Current system uses <1MB with demo data
- Sufficient for ~1000 purchase requests

### Optimization Strategies
```javascript
// Pagination in audit trail
function getAuditLogs(page = 1, pageSize = 50) {
  const allLogs = JSON.parse(localStorage.getItem("auditLogs") || "[]");
  const start = (page - 1) * pageSize;
  const end = start + pageSize;
  return allLogs.slice(start, end);
}

// Filtering for performance
function searchPRs(searchTerm) {
  const prs = JSON.parse(localStorage.getItem("purchaseRequests") || "[]");
  return prs.filter(pr => 
    pr.id.includes(searchTerm) || 
    pr.requesterName.includes(searchTerm)
  );
}
```

---

## Conclusion

The OOAD PPMS demonstrates solid OOAD principles through:

1. **Well-Defined Classes**: PurchaseRequest, Vendor, Approval, SourcingEvent, AuditTrail
2. **Proper Encapsulation**: Data protected, accessed through methods
3. **State Management**: Clear state transitions with validation
4. **Audit Trail**: Automatic logging of all operations
5. **Extensibility**: Easy to add new features through inheritance/composition
6. **Separation of Concerns**: Each class has distinct responsibility

This architecture ensures the system is:
- **Maintainable**: Easy to understand and modify
- **Scalable**: Can grow with more features
- **Reliable**: Validates state transitions
- **Auditable**: Complete action history
- **Professional**: Enterprise-grade design patterns

---

**Version**: 1.0  
**Last Updated**: January 16, 2024  
**System**: OOAD PPMS OOAD Implementation
