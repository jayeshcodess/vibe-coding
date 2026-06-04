# Frontend Test Cases

Role:
QA / Tester Persona

Task:
Define frontend test cases for the Enterprise Travel & Expense Management MVP.

Context:
User interface behavior for travel requests, approvals, expense claims, reimbursement status, role-specific views, and dashboard reporting.

Format:
- Component / Unit Test Cases
- Integration Test Cases
- End-to-End Test Cases
- Framework Recommendations

## 1. Component / Unit Test Cases

### 1.1 Travel Request Form
- Verify all required fields render: purpose, destination, start date, end date, estimated cost, attachments.
- Validate submission is blocked when required fields are empty.
- Confirm date validation prevents end date earlier than start date.
- Confirm cost field accepts only numeric input and rejects invalid values.
- Verify attachment upload control accepts allowed file types and shows upload state.
- Validate error messages display clearly for invalid fields.

### 1.2 Approval Action Panel
- Verify manager approval buttons render only for manager role.
- Confirm approve action reveals comment input and sends the correct payload.
- Confirm reject action opens reason input and enforces validation.
- Verify UI updates to show approval or rejection status after backend response.

### 1.3 Expense Claim Form
- Verify fields render: claim type, amount, date, vendor, linked travel request, receipt attachments.
- Validate that only approved travel requests are linkable.
- Confirm file upload preview appears after attaching receipts.
- Validate required fields and show correct error messages.
- Confirm submission payload contains proper claim details and attachment metadata.

### 1.4 Reimbursement Status View
- Verify reimbursement progress is displayed for `pending`, `approved`, `paid`, and `rejected` states.
- Confirm employee can see reimbursement amount, payment date, and status.
- Verify status updates refresh properly after backend response.

### 1.5 Role-Based UI Rendering
- Employee view: travel request and expense claim forms, status dashboard, submission feedback.
- Manager view: approval queue, request details, approve/reject actions.
- Finance view: reimbursement queue, claim review, status update controls.
- Admin view: user/role management and summary pages if available.

### 1.6 Reporting / Dashboard Widgets
- Verify status cards show accurate counts for pending requests, claims, and reimbursements.
- Confirm summary charts or tables filter correctly by date range and status.
- Validate navigation from dashboard widgets to detailed request/claim pages.

## 2. Integration Test Cases

### 2.1 Travel Request Flow
- Simulate filling and submitting the travel request form.
- Confirm success state and navigation to request status or list page.
- Validate submitted request appears in employee dashboard and UI list updates.

### 2.2 Approval Flow
- Simulate a manager viewing a pending request.
- Confirm the manager can approve or reject and the UI updates accordingly.
- Validate approval comments appear in request history.

### 2.3 Expense Claim Flow
- Submit an expense claim linked to an approved travel request.
- Confirm claim appears in the claim list.
- Validate claim details page renders attachments, linked travel request, and metadata.

### 2.4 Reimbursement Tracking Flow
- Simulate finance updating reimbursement status from `pending` to `paid`.
- Confirm the employee dashboard updates status and payment date.
- Validate notification banners or status messages if implemented.

## 3. End-to-End Test Cases

### 3.1 Employee Request to Approval
- Log in as employee.
- Create and submit a travel request.
- Log in as manager.
- Approve the request.
- Confirm employee sees updated approved status.

### 3.2 Expense Claim to Reimbursement
- Log in as employee.
- Submit an expense claim for an approved travel request.
- Log in as finance.
- Update reimbursement status to `paid`.
- Confirm employee sees reimbursement completion and payment date.

### 3.3 RBAC and Access Control
- Log in as employee and verify manager-only pages are inaccessible.
- Log in as manager and verify finance-only actions are inaccessible.
- Log in as finance and verify employee-only creation forms are inaccessible.

### 3.4 Validation / Error Paths
- Attempt to submit invalid travel request data and verify validation errors.
- Attempt to submit claim without required receipts and verify validation behavior.
- Confirm network failures show user-friendly error states.

## 4. Suggested Testing Frameworks

- Vue/Nuxt: Jest + Vue Test Utils and Cypress or Playwright for E2E.
- React/Next: Jest + React Testing Library and Cypress or Playwright for E2E.
- Optional: Storybook + Chromatic for UI regression and visual testing.
