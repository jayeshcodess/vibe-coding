# Backend Test Cases

Role:
QA / Tester Persona

Task:
Evaluate and document backend test cases for the Enterprise Travel & Expense Management MVP.

Context:
Backend services for travel request workflows, expense claims, reimbursement status, dashboard summaries, RBAC, and audit trails.

Format:
- API Endpoint Test Cases
- Service / Logic Test Cases
- Integration Test Cases
- Test Data and Mocks
- Framework Recommendations

## 1. API Endpoint Test Cases

### 1.1 Travel Request Endpoints
- `POST /api/travel-requests`
  - Happy path: valid travel request data returns 201 and expected request payload.
  - Validation: missing required fields returns 400 with field-specific error messages.
  - Validation: invalid date range returns 400 and descriptive error.
  - Security: unauthorized users cannot create requests for other employees.

- `GET /api/travel-requests`
  - Authenticated employees receive their own request list only.
  - Managers receive team requests; finance receives relevant claims/reimbursement requests.
  - Pagination and sorting parameters return consistent results.

- `GET /api/travel-requests/:id`
  - Authorized user receives request details and linked travel/approval metadata.
  - Unauthorized access returns 403.
  - Nonexistent request returns 404.

- `PATCH /api/travel-requests/:id/approve`
  - Manager approval updates request status to `approved` and logs manager comments.
  - Manager rejection updates status to `rejected` and saves reason text.
  - Non-manager user receives 403.
  - Approval action creates an audit trail entry.

### 1.2 Expense Claim Endpoints
- `POST /api/expense-claims`
  - Create a claim linked to an approved travel request and return 201.
  - Reject claim creation for unapproved travel requests with 400.
  - Validate required claim fields and attachments.
  - Ensure submitted claim belongs to the authenticated user.

- `GET /api/expense-claims`
  - Return claims visible to the current role.
  - Support filters by status, travel request, date range, and user.
  - Validate access control so users only see authorized records.

- `GET /api/expense-claims/:id`
  - Return expense claim details, associated travel request, and attachment metadata.
  - Unauthorized users receive 403.
  - Nonexistent claim returns 404.

### 1.3 Reimbursement Endpoints
- `PATCH /api/reimbursements/:id/status`
  - Finance users can change status; status updates persist payment amount/date when paid.
  - Validate allowed transitions (e.g. `pending` → `paid` / `rejected`).
  - Non-finance users receive 403.

- `GET /api/reimbursements`
  - Return reimbursement records scoped to role and user.
  - Support filtering by user, status, and date range.
  - Ensure accurate totals and status labels.

### 1.4 Reporting / Dashboard Endpoints
- `GET /api/dashboard/summary`
  - Return counts for pending travel requests, pending claims, and reimbursements.
  - Validate values for each role and ensure data visibility is correct.

- `GET /api/reports/spend-summary`
  - Return spend totals for travel and claims over a date range.
  - Validate parameter handling and date range boundaries.
  - Confirm returned data matches expected totals from sample records.

## 2. Service / Business Logic Test Cases

### 2.1 Travel Request Service
- Ensure travel request creation persists timestamps and initial status is `pending`.
- Validate audit log entry is created for request submission.
- Confirm invalid submission payloads fail with appropriate error responses.

### 2.2 Approval Workflow Service
- Approving a travel request updates status to `approved`, stores manager comments, and logs the action.
- Rejecting a travel request updates status to `rejected` and stores the rejection reason.
- Unauthorized approval or rejection attempts are blocked.

### 2.3 Expense Claim Service
- Ensure claims can only be created for approved travel requests.
- Validate receipt metadata is persisted and retrievable.
- Confirm claim status lifecycle transitions correctly through `submitted`, `review`, and `approved`/`rejected`.

### 2.4 Reimbursement Service
- Confirm status updates persist payment date and amount when status is set to `paid`.
- Validate that status changes are recorded for audit purposes.
- Ensure rejection/review transitions behave as expected.

### 2.5 RBAC and Authorization
- Confirm employee, manager, finance, and admin roles can only perform permitted actions.
- Unauthorized actions return 403 with clear error messages.
- Ensure resource access is limited to owned/authorized records.

## 3. Integration Test Cases

### 3.1 Travel Request and Approval
- Submit a travel request, approve it as a manager, and confirm the request state and audit trail.
- Validate the request is visible to the employee and manager after approval.

### 3.2 Expense Claim and Reimbursement
- Create an expense claim linked to an approved travel request.
- Update reimbursement status and confirm claim/reimbursement consistency.
- Validate the claim and reimbursement endpoints return matching data.

### 3.3 Audit Trail
- Confirm each create/approve/reject/reimburse action generates an audit entry.
- Validate the audit trail can be retrieved or displayed by audit-related endpoints.

## 4. Test Data and Mocks

### 4.1 Sample Entities
- Employee user with `employee` role.
- Manager user with `manager` role.
- Finance user with `finance` role.
- Approved travel request.
- Rejected travel request.
- Expense claim linked to an approved travel request.
- Reimbursement record with `pending` and `paid` statuses.

### 4.2 Mock Services
- Authentication middleware mocking JWT and role claims.
- File upload/receipt storage mocks.
- In-memory or test DB models for travel requests, claims, reimbursements, and audit logs.

## 5. Suggested Testing Frameworks

- Node.js: Jest or Mocha + Chai.
- API testing: Supertest.
- Database: In-memory SQLite, MongoDB memory server, or test containers.
- Mocking: Sinon or Jest mocks for services and repositories.
