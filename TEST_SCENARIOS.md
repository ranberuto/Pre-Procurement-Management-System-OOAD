# OOAD PPMS - Test Scenarios & Validation Guide

---

## 🧪 Pre-Deployment Testing

### Test Environment Setup
1. Open browser (Chrome, Firefox, Safari, Edge)
2. Navigate to `login.html`
3. Ensure DevTools are available (F12) for debugging
4. Clear browser cache before first test

---

## 📋 Test Scenario 1: Authentication & Navigation

### Objective
Verify login functionality and role-based access

### Steps
1. Open `login.html`
2. **Test Case 1.1**: Try logging in without credentials
   - Expected: Error toast "Please fill in all fields"
   - Result: ✅ Pass / ❌ Fail
   
3. **Test Case 1.2**: Select role but leave username/password empty
   - Expected: Error toast "Please fill in all fields"
   - Result: ✅ Pass / ❌ Fail
   
4. **Test Case 1.3**: Enter username, password, select "Buyer" role
   - Username: `buyer1`
   - Password: `test123`
   - Role: Buyer
   - Expected: Redirect to dashboard
   - Result: ✅ Pass / ❌ Fail
   
5. **Test Case 1.4**: Verify sidebar navigation shows
   - Expected: Sidebar visible with sections: Main, Procurement, Manage
   - Result: ✅ Pass / ❌ Fail
   
6. **Test Case 1.5**: Click each navigation item
   - Expected: Navigate to correct pages (prCreate, prList, sourcing, etc.)
   - Result: ✅ Pass / ❌ Fail
   
7. **Test Case 1.6**: Click Logout button
   - Expected: Return to login.html
   - Result: ✅ Pass / ❌ Fail

### Notes
- Username & password are demo (any values work)
- Role selection is mandatory
- Session stored in localStorage

---

## 📋 Test Scenario 2: Purchase Request Creation & Workflow

### Objective
Test complete PR lifecycle: Create → Submit → Approve → Verify

### Steps (Login as Buyer first)

1. **Test Case 2.1**: Navigate to "Create PR" page
   - Click: Dashboard → Create PR
   - Expected: Form displayed with fields for PR details
   - Result: ✅ Pass / ❌ Fail

2. **Test Case 2.2**: Create PR without line items
   - Try to submit form
   - Expected: Error or validation message
   - Result: ✅ Pass / ❌ Fail

3. **Test Case 2.3**: Create complete PR
   - Fill: Department, Justification
   - Add 2 line items (Item Name, Description, Qty, Unit Price)
   - Click "Submit for Approval"
   - Expected: Success toast "Purchase Request submitted"
   - Result: ✅ Pass / ❌ Fail

4. **Test Case 2.4**: Verify PR in list
   - Go to "Purchase Requests"
   - Expected: New PR visible with status "Submitted"
   - Result: ✅ Pass / ❌ Fail

5. **Test Case 2.5**: Logout and login as Approver
   - Logout
   - Login: username=`approver1`, password=`test123`, role=Approver
   - Expected: Dashboard shows pending approvals
   - Result: ✅ Pass / ❌ Fail

6. **Test Case 2.6**: Find and open PR for approval
   - Go to "Purchase Requests"
   - Click on submitted PR
   - Expected: PR details displayed with Approve/Reject buttons visible
   - Result: ✅ Pass / ❌ Fail

7. **Test Case 2.7**: Approve PR with comments
   - Add comment: "Approved. Proceed with procurement."
   - Click "Approve"
   - Expected: Success toast "Purchase Request approved"
   - Result: ✅ Pass / ❌ Fail

8. **Test Case 2.8**: Verify status change
   - Go to "Purchase Requests" list
   - Expected: PR now shows status "Approved"
   - Result: ✅ Pass / ❌ Fail

9. **Test Case 2.9**: Check audit trail
   - Go to "Audit Log"
   - Expected: See entries for PR submission and approval with timestamps
   - Result: ✅ Pass / ❌ Fail

### Expected Audit Trail Entries
```
[User: buyer1] PR created
[User: buyer1] PR submitted for approval
[User: approver1] PR approved with comment: "Approved. Proceed with procurement."
```

---

## 📋 Test Scenario 3: Vendor Accreditation

### Objective
Test vendor accreditation review process

### Steps (Login as Approver)

1. **Test Case 3.1**: Navigate to Accreditation page
   - Go to "Manage" → "Accreditation"
   - Expected: Three tabs visible: Pending Review, Approved, Rejected
   - Result: ✅ Pass / ❌ Fail

2. **Test Case 3.2**: View pending vendors
   - Click "Pending Review" tab
   - Expected: 2+ vendors listed (Unilab, Petron) with document requirements
   - Result: ✅ Pass / ❌ Fail

3. **Test Case 3.3**: View vendor details
   - Expected: See vendor name, industry, documents checklist
   - Result: ✅ Pass / ❌ Fail

4. **Test Case 3.4**: Approve a vendor
   - Click "Approve" button for Unilab
   - Expected: Success toast "Unilab accreditation approved"
   - Result: ✅ Pass / ❌ Fail

5. **Test Case 3.5**: Reject a vendor
   - Click "Reject" button for Petron
   - Expected: Success toast "Petron accreditation rejected"
   - Result: ✅ Pass / ❌ Fail

6. **Test Case 3.6**: Verify status changes
   - Click "Approved" tab
   - Expected: Unilab now in approved list
   - Result: ✅ Pass / ❌ Fail
   
7. **Test Case 3.7**: Verify rejections
   - Click "Rejected" tab
   - Expected: Petron now in rejected list
   - Result: ✅ Pass / ❌ Fail

8. **Test Case 3.8**: Check audit trail
   - Go to "Audit Log"
   - Expected: See vendor accreditation actions with user and timestamp
   - Result: ✅ Pass / ❌ Fail

---

## 📋 Test Scenario 4: Sourcing Events

### Objective
Test sourcing event creation and management

### Steps (Login as Procurement Officer)

1. **Test Case 4.1**: Navigate to Sourcing Events
   - Go to "Procurement" → "Sourcing Events"
   - Expected: Page displays with "New Sourcing Event" button
   - Result: ✅ Pass / ❌ Fail

2. **Test Case 4.2**: View active sourcing events
   - Expected: 3+ events visible with cards showing:
     - Event name
     - Type (RFQ, RFP, etc.)
     - Linked PR
     - Budget
     - Timeline
     - Progress bar
   - Result: ✅ Pass / ❌ Fail

3. **Test Case 4.3**: Create new sourcing event
   - Click "New Sourcing Event"
   - Fill form:
     - Title: "Q2 Supplies Procurement"
     - Type: "RFQ"
     - Link PR: "PR-2024-001"
     - Budget: "₱300,000"
     - Issue Date: Today
     - Closing Date: 30 days from today
     - Description: "Office supplies for Q2"
   - Click "Create Event"
   - Expected: Success toast, form clears
   - Result: ✅ Pass / ❌ Fail

4. **Test Case 4.4**: View event details
   - Click "View" on new event
   - Expected: Full event details displayed
   - Result: ✅ Pass / ❌ Fail

5. **Test Case 4.5**: Check closed events tab
   - Click "Closed Events" tab
   - Expected: See previously closed sourcing events
   - Result: ✅ Pass / ❌ Fail

---

## 📋 Test Scenario 5: Role-Based Access Control

### Objective
Verify different roles see appropriate pages

### Steps

1. **Test Case 5.1**: Login as Buyer
   - Role: Buyer
   - Expected: Can see PR creation and list
   - Expected: Cannot see accreditation
   - Result: ✅ Pass / ❌ Fail

2. **Test Case 5.2**: Login as Approver
   - Role: Approver
   - Expected: Can see PR list with approval buttons
   - Expected: Can see accreditation review
   - Result: ✅ Pass / ❌ Fail

3. **Test Case 5.3**: Check sidebar access
   - Each role should see appropriate menu items
   - Expected: Consistent navigation structure
   - Result: ✅ Pass / ❌ Fail

---

## 📋 Test Scenario 6: Audit Trail Verification

### Objective
Verify all actions are logged with complete information

### Steps

1. **Test Case 6.1**: Open Audit Log
   - Go to "Manage" → "Audit Log"
   - Expected: Table shows action history with columns: Module, Action, User, Timestamp, Status
   - Result: ✅ Pass / ❌ Fail

2. **Test Case 6.2**: Verify action details
   - Each entry should show:
     - Module (Purchase Request, Vendor, etc.)
     - Action description
     - User who performed action
     - Exact timestamp
     - Status indicator (green✅ for success, red❌ for error)
   - Result: ✅ Pass / ❌ Fail

3. **Test Case 6.3**: Perform new action and verify logging
   - Create a PR
   - Check audit log
   - Expected: New entry appears immediately
   - Result: ✅ Pass / ❌ Fail

---

## 📋 Test Scenario 7: Data Persistence

### Objective
Verify data persists in localStorage

### Steps

1. **Test Case 7.1**: Create PR and refresh page
   - Create a PR
   - Refresh browser (F5)
   - Go to "Purchase Requests"
   - Expected: PR still visible with same data
   - Result: ✅ Pass / ❌ Fail

2. **Test Case 7.2**: Logout and login again
   - Logout
   - Close browser tab
   - Reopen login.html
   - Login with different role
   - Expected: Previous PRs and audit trail still visible
   - Result: ✅ Pass / ❌ Fail

3. **Test Case 7.3**: Clear localStorage and reset
   - Open DevTools (F12)
   - Go to Application → Local Storage
   - Clear all
   - Refresh page
   - Expected: System returns to default state
   - Result: ✅ Pass / ❌ Fail

---

## 📋 Test Scenario 8: Form Validation

### Objective
Verify form fields validate correctly

### Steps

1. **Test Case 8.1**: Submit empty PR form
   - Go to "Create PR"
   - Click "Submit" without filling fields
   - Expected: Validation error or toast
   - Result: ✅ Pass / ❌ Fail

2. **Test Case 8.2**: Submit with invalid budget
   - Enter negative budget
   - Try to submit
   - Expected: Error message
   - Result: ✅ Pass / ❌ Fail

3. **Test Case 8.3**: Submit with no line items
   - Fill PR details but add 0 line items
   - Try to submit
   - Expected: Error or warning
   - Result: ✅ Pass / ❌ Fail

---

## 📋 Test Scenario 9: Navigation & Links

### Objective
Verify all navigation works correctly

### Steps

1. **Test Case 9.1**: Test all sidebar links
   - Each link should navigate to correct page
   - Current page should show as "active"
   - Expected: All links functional
   - Result: ✅ Pass / ❌ Fail

2. **Test Case 9.2**: Test back navigation
   - Use browser back button
   - Expected: Navigate to previous page
   - Result: ✅ Pass / ❌ Fail

3. **Test Case 9.3**: Test logout from each page
   - Go to different pages
   - Click logout from each
   - Expected: All redirect to login.html
   - Result: ✅ Pass / ❌ Fail

---

## 📋 Test Scenario 10: Notifications & UX

### Objective
Verify user feedback is clear and helpful

### Steps

1. **Test Case 10.1**: Success notifications
   - Perform any successful action (create, approve, etc.)
   - Expected: Green toast appears with success message
   - Result: ✅ Pass / ❌ Fail

2. **Test Case 10.2**: Error notifications
   - Perform invalid action (submit empty form)
   - Expected: Red toast appears with error message
   - Result: ✅ Pass / ❌ Fail

3. **Test Case 10.3**: Notification auto-dismiss
   - Trigger any notification
   - Expected: Toast disappears after ~3 seconds
   - Result: ✅ Pass / ❌ Fail

4. **Test Case 10.4**: Status badges
   - View any list page (PRs, Vendors, Events)
   - Expected: Status shown with color-coded badges
   - Result: ✅ Pass / ❌ Fail

---

## 📋 Test Scenario 11: Responsive Design

### Objective
Verify system works on different screen sizes

### Steps

1. **Test Case 11.1**: Desktop view (1920x1080)
   - Open system
   - Expected: Full layout with sidebar and content
   - Result: ✅ Pass / ❌ Fail

2. **Test Case 11.2**: Tablet view (768x1024)
   - Resize browser or use DevTools device emulation
   - Expected: Layout adapts, sidebar may collapse
   - Result: ✅ Pass / ❌ Fail

3. **Test Case 11.3**: Mobile view (375x667)
   - Simulate mobile device
   - Expected: Mobile-optimized layout, touch-friendly buttons
   - Result: ✅ Pass / ❌ Fail

4. **Test Case 11.4**: Form filling on mobile
   - Fill a form on mobile
   - Expected: Fields clearly visible, keyboard works
   - Result: ✅ Pass / ❌ Fail

---

## 📋 Test Scenario 12: Browser Compatibility

### Objective
Verify system works in all major browsers

### Test Browsers
- ✅ Chrome 90+
- ✅ Firefox 88+
- ✅ Safari 14+
- ✅ Edge 90+

### Test on Each
1. Open login.html
2. Complete authentication
3. Navigate through pages
4. Create PR
5. Check audit trail
6. Expected: All features work identically
7. Result: ✅ Pass / ❌ Fail for each browser

---

## ✅ Final Validation Checklist

### Functionality
- [ ] Authentication works
- [ ] All 11 pages load correctly
- [ ] Navigation between pages works
- [ ] Forms submit without errors
- [ ] Data persists across refreshes
- [ ] Audit trail captures all actions
- [ ] Roles restrict access correctly
- [ ] Notifications display properly

### User Experience
- [ ] UI is responsive and visually appealing
- [ ] Forms are intuitive and clear
- [ ] Buttons and links are clickable
- [ ] Status indicators are visible
- [ ] Navigation is logical
- [ ] Feedback is immediate and clear

### Data Integrity
- [ ] No data loss on refresh
- [ ] Proper state transitions enforced
- [ ] Audit trail is complete
- [ ] User actions are attributed correctly
- [ ] Timestamps are accurate

### Performance
- [ ] Pages load quickly
- [ ] Forms respond instantly
- [ ] No console errors
- [ ] Storage is efficient
- [ ] Animations are smooth

### Browser Compatibility
- [ ] Works in Chrome
- [ ] Works in Firefox
- [ ] Works in Safari
- [ ] Works in Edge

---

## 🐛 Bug Report Template

If you find an issue, please note:

```
Bug Report: [Title]

Severity: High / Medium / Low
Steps to Reproduce:
1. [Step 1]
2. [Step 2]
3. [Step 3]

Expected Result:
[What should happen]

Actual Result:
[What actually happened]

Environment:
- Browser: [Name & Version]
- OS: [Windows/Mac/Linux]
- Screen Size: [Resolution]

Additional Notes:
[Any other relevant information]

Console Errors: [Screenshots or error messages from DevTools]
```

---

## 📊 Test Summary Report

After completing all test scenarios, fill out:

| Scenario | Passed | Failed | Notes |
|----------|--------|--------|-------|
| 1. Authentication | ✅ | ❌ | [notes] |
| 2. PR Workflow | ✅ | ❌ | [notes] |
| 3. Accreditation | ✅ | ❌ | [notes] |
| 4. Sourcing Events | ✅ | ❌ | [notes] |
| 5. Role-Based Access | ✅ | ❌ | [notes] |
| 6. Audit Trail | ✅ | ❌ | [notes] |
| 7. Data Persistence | ✅ | ❌ | [notes] |
| 8. Form Validation | ✅ | ❌ | [notes] |
| 9. Navigation | ✅ | ❌ | [notes] |
| 10. Notifications | ✅ | ❌ | [notes] |
| 11. Responsive Design | ✅ | ❌ | [notes] |
| 12. Browser Compatibility | ✅ | ❌ | [notes] |

**Overall Status:** ✅ Ready for Production / ⚠️ Minor Issues / ❌ Major Issues

---

**Testing Date:** _______________  
**Tested By:** _______________  
**Sign-Off:** _______________  

---
