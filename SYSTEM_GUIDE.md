# E-PROC Pre-Procurement Management System (PPMS)

## System Overview

OOAD PPMS is a comprehensive Object-Oriented Analysis & Design (OOAD) based procurement management system designed for managing the entire pre-procurement lifecycle including purchase requests, vendor management, RFQ issuance, bid evaluation, and audit trail tracking.

## Key Features

### 1. **Authentication & Role-Based Access Control**
- Three primary roles: Buyer, Vendor, and Approver
- Secure login with role selection
- Session-based access control using localStorage
- Automatic audit logging of all authentication events

### 2. **Purchase Request Management**
- **Draft Phase**: Create detailed purchase requests with line items
- **Submission Phase**: Submit requests for approval routing
- **Approval Phase**: Multi-level approval workflow with comments
- **State Transitions**: Draft → Submitted → Approved/Rejected
- Implemented using OOAD `PurchaseRequest` class

### 3. **Sourcing Events**
- Create and manage RFQ, RFP, and public bidding events
- Link sourcing events to purchase requests
- Track vendor participation and bid submissions
- Timeline management with progress tracking
- Status tracking: Active, Closed, Cancelled

### 4. **Vendor Management**
- **Vendor Registry**: Maintain comprehensive vendor database
- **Accreditation System**: 
  - Pending accreditations review interface
  - Approve/reject vendor applications
  - Track accreditation status and documents
- **Rating System**: Rate vendors (0-5 stars)
- **Contact Management**: Store vendor contact information
- Implemented using OOAD `Vendor` class

### 5. **RFQ Management**
- Create and distribute Request for Quotations
- Track RFQ status and responses
- Manage vendor responses and comparisons

### 6. **Bid Opening & Evaluation**
- Bid submission tracking
- Compliance verification
- Bid comparison and evaluation
- Award winner selection
- Status: Open, In Progress, Closed

### 7. **Audit Trail & Compliance**
- Comprehensive system activity logging
- Track all procurement actions with timestamps
- User-level action tracking
- Module-wise activity monitoring
- Automatic status indicators (success/error/warning/info)
- Implemented using OOAD `AuditTrail` class

### 8. **Multi-Level Approval Workflow**
- Structured approval process with comments
- Approval tracking and timestamps
- Rejection with documented reasons
- Status tracking: Pending, Approved, Rejected
- Implemented using OOAD `Approval` class

## Object-Oriented Design (OOAD) Implementation

### Core Classes

#### PurchaseRequest
```javascript
class PurchaseRequest {
  - id: String
  - requesterName: String
  - requesterDept: String
  - items: Array
  - estimatedBudget: Number
  - justification: String
  - status: String (Draft, Submitted, Approved, Rejected)
  - createdDate: Date
  - submittedDate: Date
  - approvedDate: Date
  - approverComments: String
  
  Methods:
  - submit(): Changes status from Draft to Submitted
  - approve(approverName, comments): Approves PR
  - reject(approverName, comments): Rejects PR
}
```

#### Vendor
```javascript
class Vendor {
  - id: String
  - name: String
  - industry: String
  - contactEmail: String
  - contactPhone: String
  - accreditationStatus: String (Pending, Approved, Rejected, Suspended)
  - rating: Number (0-5)
  - registrationDate: Date
  - documents: Array
  
  Methods:
  - updateAccreditationStatus(newStatus, reviewerName): Updates status
  - setRating(newRating, reviewer): Sets vendor rating
}
```

#### Approval
```javascript
class Approval {
  - id: String
  - requestId: String
  - approverId: String
  - approverName: String
  - status: String (Pending, Approved, Rejected)
  - createdDate: Date
  - reviewDate: Date
  - comments: String
  
  Methods:
  - approve(comments): Sets status to Approved
  - reject(comments): Sets status to Rejected
}
```

#### SourcingEvent
```javascript
class SourcingEvent {
  - id: String
  - title: String
  - type: String (RFQ, RFP, BIDDING, NEGOTIATED)
  - linkedPR: String
  - budget: Number
  - issueDate: Date
  - closingDate: Date
  - status: String (Active, Closed, Cancelled)
  - bids: Array
  - winner: String
  
  Methods:
  - addBid(vendor, amount, compliance): Adds bid submission
  - selectWinner(vendorName): Awards sourcing event
}
```

#### AuditTrail
```javascript
class AuditTrail {
  - id: String
  - module: String
  - action: String
  - status: String (success, error, warning, info)
  - timestamp: Date
  - user: String
}
```

## System Architecture

### Frontend Stack
- **HTML5**: Semantic structure
- **CSS3**: Modern responsive design with gradients, animations, Grid/Flexbox
- **JavaScript (ES6+)**: OOAD implementations, state management
- **Icons**: Font Awesome 6.4.0

### Design Patterns
1. **OOAD Principles**: Encapsulation, Abstraction, Inheritance, Polymorphism
2. **Role-Based Access Control**: Different views for different actor types
3. **State Machine**: Purchase Request lifecycle management
4. **Observer Pattern**: Audit trail logging on all state changes
5. **Repository Pattern**: LocalStorage-based data persistence

### Color Scheme
- **Primary**: #667eea (Purple) - Brand color, CTAs
- **Secondary**: #764ba2 (Dark Purple) - Gradients, accents
- **Success**: #48bb78 (Green) - Approve, success states
- **Error**: #e74c3c (Red) - Reject, error states
- **Warning**: #f39c12 (Orange) - Pending, caution states
- **Info**: #1abc9c (Teal) - Information, active states

## File Structure

```
/
├── index.html / login.html          # Entry point with role-based login
├── dashboard.html                   # Main dashboard with overview
├── prCreate.html                    # Create purchase requests
├── prList.html                      # List all purchase requests
├── prView.html                      # View & approve individual PRs
├── sourcing.html                    # Manage sourcing events
├── rfqList.html                     # RFQ management interface
├── bidOpen.html                     # Bid opening & evaluation
├── vendorProfile.html               # Vendor registry
├── accreditation.html               # Vendor accreditation review
├── audit.html                       # System audit trail
├── app.js                           # Core OOAD classes & functions
├── style.css                        # Comprehensive styling (1300+ lines)
├── README.md                        # This file
└── background.txt                   # Original requirements document
```

## User Roles & Permissions

### 1. **Requisitioner (Buyer)**
- Create and submit purchase requests
- View PR status and history
- Cannot approve PRs

### 2. **Approver**
- View all submitted purchase requests
- Approve or reject PRs with comments
- Access audit trail for compliance

### 3. **Procurement Officer**
- Manage sourcing events (RFQ, RFP, Bidding)
- Issue RFQs to vendors
- Conduct bid opening and evaluation
- Award contracts

### 4. **Vendor**
- Submit RFQ responses
- View accreditation status
- Manage vendor profile

### 5. **Accreditation Committee**
- Review vendor accreditation documents
- Approve or reject vendor applications
- Set vendor ratings

## Workflow Example: Purchase Request Lifecycle

1. **Requisitioner** creates PR with line items and budget
   - State: `Draft`

2. **Requisitioner** submits PR for approval
   - State: `Submitted`
   - Audit Log: "PR-2024-001 submitted"

3. **Approver** reviews PR with full details
   - Can view all line items, budget, justification
   - Has two options: Approve or Reject

4. **Approver** approves PR with comments
   - State: `Approved`
   - Audit Log: "PR-2024-001 approved by [Approver Name] with comment: [comment]"
   - System notification sent

5. **Procurement Officer** creates sourcing event linked to approved PR
   - Creates SourcingEvent object
   - Issues RFQ to qualified vendors

## Getting Started

### 1. **First Time Setup**
- Open `login.html` in a modern web browser
- Select role: Buyer, Vendor, or Approver
- Enter credentials (any username/password for demo)
- Click "Sign In"

### 2. **As a Buyer/Requisitioner**
1. Go to Dashboard for overview
2. Click "Create PR" to initiate a new purchase request
3. Fill in PR details and line items
4. Submit for approval
5. Monitor status in Purchase Requests list

### 3. **As an Approver**
1. Go to Dashboard to see pending approvals
2. Click on PR requiring approval
3. Review all details (line items, budget, justification)
4. Add approval comments
5. Click "Approve" or "Reject"

### 4. **As a Procurement Officer**
1. Go to Sourcing Events
2. Create new event (RFQ, RFP, or Bidding)
3. Link to approved PR
4. Set timeline and budget
5. Invite vendors
6. Track bids and responses

### 5. **As Accreditation Committee**
1. Go to Vendor Accreditation
2. Review pending applications
3. Check required documents
4. Approve or reject vendors

## Technology Stack

- **Runtime**: Browser-based (no server required for demo)
- **Storage**: Browser LocalStorage (up to 5-10MB per domain)
- **Authentication**: Session-based with role storage
- **Data Persistence**: JSON serialization to LocalStorage
- **UI Components**: Custom CSS, no external frameworks
- **Icons**: Font Awesome 6.4.0 CDN

## Browser Compatibility

- Chrome/Chromium 90+
- Firefox 88+
- Safari 14+
- Edge 90+
- Modern mobile browsers

## Development Guidelines

### Adding New Objects
1. Create new class extending from base pattern in app.js
2. Implement required methods for state management
3. Add audit logging for all state changes
4. Update UI components to display/interact with new object

### State Management
All state transitions should:
- Update object status property
- Log audit trail entry
- Trigger UI notification (showToast)
- Update localStorage

### Audit Trail
Every action should call:
```javascript
logAuditTrail(module, action, status);
// Examples:
logAuditTrail("Purchase Request", "PR-001 submitted", "success");
logAuditTrail("Vendor Accreditation", "Vendor X approved", "success");
```

## Key Constraints & Exclusions

### **Included in Scope:**
✅ Pre-procurement planning and sourcing activities
✅ Purchase request creation and approval workflows
✅ Vendor accreditation and qualification
✅ RFQ issuance and bid evaluation
✅ Audit trail and compliance tracking

### **Excluded from Scope:**
❌ Payment processing and financial transactions
❌ Inventory management and warehousing
❌ Contract execution beyond award phase
❌ ERP system integration
❌ Shipping and logistics tracking

## Future Enhancements

1. **Backend Integration**
   - Replace LocalStorage with server-side database
   - Implement REST API endpoints
   - Add multi-user concurrent access

2. **Advanced Features**
   - Email notifications for approvals
   - Document upload and storage (S3/CloudStorage)
   - Advanced analytics and reporting
   - Vendor performance metrics

3. **Compliance & Security**
   - Role-based encryption
   - Digital signature support
   - 2FA authentication
   - Data audit logs with immutable records

4. **Mobile Support**
   - Responsive mobile UI
   - Native mobile apps
   - Push notifications

## Testing Scenarios

### Test 1: Complete PR Workflow
1. Login as Buyer
2. Create PR with 3 line items
3. Submit for approval
4. Logout
5. Login as Approver
6. Find and approve PR
7. Verify audit trail entry

### Test 2: Vendor Accreditation
1. Go to Accreditation page
2. Review pending vendor applications
3. Approve one vendor
4. Reject one vendor
5. Check audit trail

### Test 3: Sourcing Event
1. Go to Sourcing Events
2. Create new RFQ event
3. Link to approved PR
4. Set timeline
5. Verify progress tracking

## Support & Documentation

- **Issues**: Check audit trail for system events
- **Data**: Check browser DevTools → Application → Local Storage
- **Logs**: Open browser console for JavaScript logs

## License

This system is part of an Object-Oriented Analysis & Design (OOAD) academic project.

---

**Version**: 1.0  
**Last Updated**: January 16, 2024  
**System**: E-PROC Pre-Procurement Management System (PPMS)
