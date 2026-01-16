# OOAD PPMS - Quick Reference Guide

## System Login

**URL:** Open `login.html` in your browser

**Credentials (any username/password work in demo):**
- Username: `admin`, `buyer`, `vendor`, `approver`
- Password: Any value
- Role: Select from dropdown (Buyer, Vendor, or Approver)

**Demo Users:**
- Lanbert Francisco (Requisitioner)
- Ginifeye Mendoza (Buyer)
- Aldrin Meniano (Approver)

---

## Main Workflows

### 1. CREATE & SUBMIT PURCHASE REQUEST (Buyer/Requisitioner)

**Step 1:** Login as Buyer → Go to Dashboard
**Step 2:** Click "Create PR" or navigate to prCreate.html
**Step 3:** Fill in:
  - Department/Cost Center
  - Justification
  - Line Items (Item, Description, Quantity, Unit Price)
  - Total Budget

**Step 4:** Choose:
  - **Save as Draft** - Come back later to edit
  - **Submit for Approval** - Route to Approver

**Expected Outcome:**
- PR gets unique ID (e.g., PR-2024-001)
- Audit trail logs the submission
- Toast notification confirms action

---

### 2. APPROVE/REJECT PURCHASE REQUEST (Approver)

**Step 1:** Login as Approver → Go to Dashboard
**Step 2:** View "Pending Approvals" section showing PRs awaiting review
**Step 3:** Click on PR to view full details:
  - Requester information
  - All line items
  - Budget breakdown
  - Original justification

**Step 4:** Add comments (optional) in "Approval Comments" field
**Step 5:** Click either:
  - **Approve** ✔️ - PR moves to Approved status
  - **Reject** ✗ - PR moves to Rejected status

**Expected Outcome:**
- PR status changes
- Audit trail records approval/rejection with your comments
- System displays confirmation toast

---

### 3. MANAGE VENDORS & ACCREDITATION (Accreditation Committee)

**Step 1:** Go to "Vendors" page
  - View all registered vendors
  - See vendor ratings and accreditation status

**Step 2:** Go to "Accreditation" page to review applications
  - **Pending Review Tab**: New vendor applications
  - **Approved Tab**: Active vendors
  - **Rejected Tab**: Declined applications

**Step 3:** For each pending vendor, review:
  - Business Registration Certificate
  - BIR Tax Clearance
  - Financial Statements
  - Insurance/Compliance Documents

**Step 4:** Action buttons:
  - **Approve** - Vendor becomes eligible for RFQ participation
  - **Reject** - Vendor cannot submit bids

**Expected Outcome:**
- Vendor status updated
- Audit trail records the decision
- Vendor notified of status change

---

### 4. CREATE SOURCING EVENT (Procurement Officer)

**Step 1:** Go to "Sourcing Events"
**Step 2:** Click "+ New Sourcing Event"
**Step 3:** Fill in form:
  - **Event Title** - e.g., "Q1 Office Supplies Procurement"
  - **Event Type** - RFQ, RFP, Public Bidding, or Negotiated
  - **Link to PR** - Select approved PR
  - **Estimated Budget** - Total procurement budget
  - **Timeline** - Issue date and closing date
  - **Description** - Scope of goods/services
  - **Vendor Qualifications** - Required certifications/experience

**Step 4:** Click "Create Event"

**Expected Outcome:**
- Event gets ID (e.g., SE-2024-001)
- Status set to "Active"
- Timeline and progress tracking available

---

### 5. CONDUCT BID OPENING & EVALUATION (Procurement Officer)

**Step 1:** Go to "Bid Opening" page
**Step 2:** Select completed sourcing event
**Step 3:** View all submitted bids with details:
  - Vendor name
  - Bid amount
  - Compliance status (Compliant/Non-compliant)
  - Submission date

**Step 4:** Compare bids:
  - Lowest compliant bid
  - Vendors with issues
  - Price variations

**Step 5:** Award to winner:
  - Click "Award" on selected bid
  - Event status changes to "Closed"
  - Winner recorded in audit trail

---

### 6. MONITOR SYSTEM ACTIVITY (All Users)

**Step 1:** Go to "Audit Log" page
**Step 2:** View all system actions:
  - Module (Purchase Request, Vendor, RFQ, etc.)
  - Action description
  - Timestamp
  - User who performed action
  - Status indicator

**Step 3:** Filter/Search:
  - By date range
  - By module
  - By user
  - By status

**Purpose:** Compliance verification, issue tracking, audit preparation

---

## Page Navigation Map

```
Dashboard (Home Hub)
├── Procurement
│   ├── Create PR
│   ├── Purchase Requests (List/View/Approve)
│   ├── Sourcing Events (Create/View)
│   ├── RFQ Management
│   └── Bid Opening (Evaluate/Award)
├── Manage
│   ├── Vendors (Registry/Profile)
│   ├── Accreditation (Review/Approve)
│   └── Audit Log (Track/Compliance)
└── Login/Logout
```

---

## Common Tasks & Quick Access

| Task | Page | Role | Time |
|------|------|------|------|
| Create PR | prCreate.html | Buyer | 5 min |
| Submit PR | prCreate.html | Buyer | 2 min |
| Approve PR | prView.html | Approver | 3 min |
| Check PR Status | prList.html | Any | 1 min |
| Review Vendor App | accreditation.html | Committee | 10 min |
| Create RFQ Event | sourcing.html | Officer | 8 min |
| Evaluate Bids | bidOpen.html | Officer | 15 min |
| Check Activity | audit.html | Any | 5 min |

---

## Key Status Values

### Purchase Request Status
- **Draft** - Not yet submitted (editable)
- **Submitted** - Awaiting approval (read-only)
- **Approved** - Cleared for procurement (final)
- **Rejected** - Denied (can resubmit)

### Vendor Accreditation Status
- **Pending** - Under review
- **Approved** - Active, can bid
- **Rejected** - Cannot participate
- **Suspended** - Temporarily inactive

### Sourcing Event Status
- **Active** - Accepting bids
- **Closed** - Winner selected
- **Cancelled** - Event terminated

### Bid Status
- **Submitted** - Received
- **Compliant** - Meets requirements
- **Non-Compliant** - Has issues
- **Awarded** - Selected winner

---

## Audit Trail Fields

Every action in the system logs:
```
{
  id: "AUD-1234567890",
  module: "Purchase Request",
  action: "PR-2024-001 approved by Aldrin Meniano",
  status: "success",
  timestamp: "2024-01-16 14:32:45",
  user: "aldrin.meniano"
}
```

**Modules Tracked:**
- Authentication (login/logout)
- Purchase Request (create, submit, approve, reject)
- Vendor Accreditation (status changes, approvals)
- Sourcing Events (creation, bid tracking)
- RFQ Management (issuance, responses)
- Bid Opening (evaluation, awards)

---

## Keyboard Shortcuts

| Action | Shortcut |
|--------|----------|
| Logout | Click profile button |
| View Approvals | Dashboard → Pending Approvals |
| New PR | prCreate.html |
| PR List | prList.html |
| Vendors | vendorProfile.html |
| Accreditation | accreditation.html |
| Audit Trail | audit.html |

---

## Troubleshooting

### "Session Expired / Not Authenticated"
- **Cause:** Logged out or cookie cleared
- **Fix:** Go to login.html and re-authenticate

### "PR Not Visible in List"
- **Cause:** Different user/role created it
- **Fix:** PR visible only to requester and approvers

### "Cannot Approve PR"
- **Cause:** Not logged in as Approver
- **Fix:** Logout and login with Approver role

### "Vendor Not in Accreditation List"
- **Cause:** Still Pending or already Approved
- **Fix:** Check the appropriate tab

### "Sourcing Event Not Linking"
- **Cause:** PR not Approved status
- **Fix:** First get PR approved, then create event

---

## Data Storage & Privacy

**Where Data is Stored:**
- Browser LocalStorage (client-side)
- Does not persist across browsers
- Clears when cache is cleared

**To Export Data:**
1. Open DevTools (F12)
2. Go to Application → Local Storage
3. Copy relevant JSON values
4. Save to file for backup

**To Clear Data:**
1. Open DevTools
2. Application → Local Storage → Clear All
3. Re-login to reset

---

## Performance Tips

1. **Faster Navigation:** Use sidebar menu instead of browser back button
2. **Quick Approval:** Open prList first, then click on pending PR
3. **Audit Searches:** Use filters to narrow down large logs
4. **Mobile Usage:** System is responsive, works on tablets/phones

---

## Contact & Support

**System:** E-PROC Pre-Procurement Management System (PPMS)
**Version:** 1.0
**Last Updated:** January 16, 2024

For issues, check:
1. Browser console for errors
2. Audit log for action history
3. System Guide (SYSTEM_GUIDE.md) for detailed documentation

---
