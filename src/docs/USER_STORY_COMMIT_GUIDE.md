# User Story Commit Guide

This guide splits the full FADSS system into user-story sized work so commits, branches, GitHub Issues, and pull requests are easier to review.

This is documentation only. Do not change existing logic or functions just to match this guide. When committing an already working feature, stage only the files listed under that user story plus direct supporting evidence or documentation.

## Safe Commit Workflow

1. Confirm the app is working before splitting work.
2. Create one GitHub Issue per user story, using the `US-##` tracking ID.
3. Create the matching branch name from this guide.
4. Stage only the files for that user story when possible.
5. Run checks before committing:

```text
cd backend
python manage.py check
python manage.py test

cd ../frontend
npm run build
```

6. Commit with the suggested message format.
7. Open a pull request linked to the issue.
8. Verify the acceptance criteria before merging.

If the current folder is not yet a Git repository, initialize or clone it first before using the commit commands:

```text
git init
git add .
git commit -m "Initial working system baseline"
```

After the baseline exists, use the user-story commits below for future changes or for carefully reconstructing history.

## Push Order

1. Sprint 1: `US-01`, `US-02`, `US-03`
2. Sprint 2: `US-05`, `US-04`, `US-06`
3. Sprint 3: `US-07`, `US-08`, `US-09`, `US-10`, `US-11`
4. Sprint 4: `US-12`, `US-13`, `US-14`

## Commit Rules

- Keep commits focused on one user story.
- Do not include `frontend/node_modules/`, `frontend/dist/`, `backend/db.sqlite3`, logs, media uploads, or `__pycache__/` files unless intentionally required.
- Do not mix unrelated cleanup with feature commits.
- If a file belongs to multiple stories, commit it with the story where the actual change was made.
- For documentation evidence, include only relevant files under `docs/`.

## US-01 Authentication

### Title
Secure Login for Barangay Officials

### User Story
As a barangay official, I want to log in securely using my credentials, so that only authorized personnel can access the system and resident data is protected.

### Story Points
3

### Branch
`feature/US-01-authentication`

### Tasks
- Implement login form with username and password fields.
- Add credential validation against the database using hashed passwords.
- Reject invalid credentials with appropriate error messages.
- Create and manage user sessions upon successful login.
- Implement session expiry and logout functionality.
- Update supporting repository evidence in `docs/` when applicable.

### Acceptance Criteria
- Valid credentials allow login and redirect to the dashboard.
- Invalid credentials are rejected with a clear error message.
- User sessions are created securely and expire after inactivity.
- Multiple failed login attempts are handled.
- Supporting repository evidence in `docs/` is updated when applicable.

### Suggested Files
- `backend/apps/users/views.py`
- `backend/apps/users/authentication.py`
- `backend/apps/users/serializers.py`
- `backend/apps/users/urls.py`
- `backend/apps/users/permissions.py`
- `backend/apps/users/models.py`
- `frontend/src/context/AuthContext.jsx`
- `frontend/src/api/auth.js`
- `frontend/src/api/axios.js`
- `frontend/src/components/common/ProtectedRoute.jsx`
- `frontend/src/pages/auth/Login.jsx`
- `frontend/src/App.jsx`

### Suggested Commit
`US-01: implement secure authentication`

## US-02 Beneficiary Management

### Title
Encode Resident Socio-Economic and Welfare Profiling Data

### User Story
As a barangay official, I want to encode residents' socio-economic and welfare profiling data collected during household visits, so that all data is stored in a centralized database and readily available for program evaluation.

### Story Points
5

### Branch
`feature/US-02-beneficiary-management`

### Tasks
- Design and implement the beneficiary data entry form.
- Add field-level validation.
- Implement duplicate detection logic.
- Save validated data correctly to the database.
- Update supporting repository evidence in `docs/`.

### Acceptance Criteria
- Required fields are validated before saving.
- Data is saved correctly and retrievable.
- Duplicate resident entries are detected and flagged.
- Completed work stays within MVP/documentation scope.
- Supporting repository evidence is updated.

### Suggested Files
- `backend/apps/beneficiaries/models.py`
- `backend/apps/beneficiaries/serializers.py`
- `backend/apps/beneficiaries/views.py`
- `backend/apps/beneficiaries/urls.py`
- `backend/apps/beneficiaries/signals.py`
- `backend/apps/beneficiaries/tests.py`
- `backend/apps/beneficiaries/migrations/`
- `frontend/src/api/beneficiaries.js`
- `frontend/src/pages/official/BeneficiaryForm.jsx`
- `frontend/src/pages/official/BeneficiaryList.jsx`
- `frontend/src/pages/official/BeneficiaryDetail.jsx`
- `frontend/src/pages/official/HouseholdManagement.jsx`

### Suggested Commit
`US-02: add beneficiary profile management`

## US-03 Criteria Management

### Title
Manage Scoring Criteria and Weights for Ranking Model

### User Story
As a barangay official or administrator, I want to manage scoring criteria and their corresponding weights, so that the ranking model can be updated whenever DOLE guidelines change.

### Story Points
5

### Branch
`feature/US-03-criteria-management`

### Tasks
- Build criteria management interface.
- Implement weight input and validation.
- Restrict criteria management to authorized roles.
- Log all criteria changes to audit trail.
- Update supporting repository evidence.

### Acceptance Criteria
- Authorized users can add, edit, and deactivate criteria.
- Unauthorized users cannot access criteria management.
- Changes are recorded in audit trail.
- Completed work stays within MVP/documentation scope.

### Suggested Files
- `backend/apps/criteria/models.py`
- `backend/apps/criteria/serializers.py`
- `backend/apps/criteria/views.py`
- `backend/apps/criteria/urls.py`
- `backend/apps/criteria/admin.py`
- `backend/apps/criteria/migrations/`
- `frontend/src/api/criteria.js`
- `frontend/src/pages/admin/CriteriaManagement.jsx`

### Suggested Commit
`US-03: add criteria management`

## US-04 Scoring and Ranking

### Title
Automated Weighted Scoring and Ranking of Residents per Program Cycle

### User Story
As a barangay official, I want the system to automatically rank residents based on a weighted scoring model per program cycle, so that participant selection is objective and consistent.

### Story Points
8

### Branch
`feature/US-04-scoring-ranking`

### Tasks
- Implement weighted scoring computation.
- Generate ranked list per cycle.
- Implement tie-breaking logic.
- Link scores and rankings to program cycle.
- Update repository evidence.

### Acceptance Criteria
- Scores are computed correctly.
- Residents are ranked highest to lowest.
- Tie-breaking is applied.
- Rankings are linked per program cycle.

### Suggested Files
- `backend/apps/scoring/engine.py`
- `backend/apps/scoring/views.py`
- `backend/apps/scoring/urls.py`
- `backend/apps/scoring/tests.py`
- `backend/apps/criteria/models.py`
- `backend/apps/cycles/models.py`
- `backend/apps/cycles/serializers.py`
- `backend/apps/cycles/views.py`
- `frontend/src/api/scoring.js`
- `frontend/src/pages/official/ScoringRanking.jsx`
- `frontend/src/pages/official/CycleDetail.jsx`

### Suggested Commit
`US-04: implement weighted scoring and ranking`

## US-05 Program Cycle Management

### Title
Create and Track Program Cycles per TUPAD Implementation

### User Story
As a barangay official, I want to create a new program cycle for each TUPAD implementation, so that each cycle is tracked separately.

### Story Points
3

### Branch
`feature/US-05-program-cycles`

### Tasks
- Build program cycle creation form.
- Store each cycle as a unique record.
- Link rankings and participation records.
- Prevent duplicate cycle entries.
- Update repository evidence.

### Acceptance Criteria
- Each cycle has unique metadata.
- Rankings and participation link correctly.
- Duplicate cycles are prevented.
- Completed work stays within scope.

### Suggested Files
- `backend/apps/cycles/models.py`
- `backend/apps/cycles/serializers.py`
- `backend/apps/cycles/views.py`
- `backend/apps/cycles/urls.py`
- `backend/apps/cycles/migrations/`
- `frontend/src/api/cycles.js`
- `frontend/src/pages/official/CycleList.jsx`
- `frontend/src/pages/official/CycleDetail.jsx`

### Suggested Commit
`US-05: add program cycle management`

## US-06 Participation Recording

### Title
Record TUPAD Participation Details per Resident per Cycle

### User Story
As a barangay official, I want to record TUPAD participation details per resident per cycle, so that participation history is documented and traceable.

### Story Points
5

### Branch
`feature/US-06-participation-recording`

### Tasks
- Build participation recording form.
- Link record to resident and cycle.
- Create audit log upon submission.
- Validate required fields.
- Update repository evidence.

### Acceptance Criteria
- Records link to correct resident and cycle.
- Project name, days worked, and period are stored.
- Audit log is created.
- Required fields are validated.

### Suggested Files
- `backend/apps/cycles/models.py`
- `backend/apps/cycles/serializers.py`
- `backend/apps/cycles/views.py`
- `backend/apps/cycles/urls.py`
- `backend/apps/cycles/migrations/`
- `frontend/src/api/cycles.js`
- `frontend/src/pages/official/ParticipationRecord.jsx`
- `frontend/src/pages/official/BeneficiaryDetail.jsx`
- `frontend/src/pages/resident/ParticipationHistory.jsx`

### Suggested Commit
`US-06: record resident participation`

## US-07 Audit Trail

### Title
View Audit Trail of Participant Selection and Program Recording Activities

### User Story
As a barangay official, I want to view an audit trail of all participant selection and program recording activities, so that accountability and transparency are maintained.

### Story Points
3

### Branch
`feature/US-07-audit-trail`

### Tasks
- Implement audit log capture.
- Store user identity, action, timestamp.
- Build audit trail interface.
- Enforce immutability.
- Update evidence.

### Acceptance Criteria
- Relevant actions are logged.
- Audit entries cannot be modified or deleted.
- Audit trail is viewable by authorized users.
- Entries identify action and user.

### Suggested Files
- `backend/apps/audit/models.py`
- `backend/apps/audit/serializers.py`
- `backend/apps/audit/views.py`
- `backend/apps/audit/urls.py`
- `backend/apps/audit/services.py`
- `backend/apps/audit/signals.py`
- `backend/apps/audit/migrations/`
- `frontend/src/api/audit.js`
- `frontend/src/pages/official/AuditTrail.jsx`

### Suggested Commit
`US-07: add audit trail`

## US-08 Resident Account

### Title
Create Resident Account Linked to Existing Beneficiary Record

### User Story
As a barangay official, I want to create a resident account linked to an existing beneficiary record, so that residents can access their own data.

### Story Points
3

### Branch
`feature/US-08-resident-account`

### Tasks
- Build resident account creation interface.
- Require existing beneficiary record.
- Generate resident credentials.
- Restrict access to own data.
- Update evidence.

### Acceptance Criteria
- Account creation requires linked beneficiary.
- Account is associated correctly.
- Resident accesses only own data.
- Completed work stays within scope.

### Suggested Files
- `backend/apps/users/models.py`
- `backend/apps/users/serializers.py`
- `backend/apps/users/views.py`
- `backend/apps/users/urls.py`
- `backend/apps/users/permissions.py`
- `backend/apps/users/migrations/`
- `frontend/src/api/users.js`
- `frontend/src/pages/admin/UserManagement.jsx`

### Suggested Commit
`US-08: link resident accounts to beneficiaries`

## US-09 Resident Portal Profile

### Title
Resident Views Own Socio-Economic Profile and Welfare Data via Portal

### User Story
As a resident, I want to log in and view my own current socio-economic profile and welfare data, so that I can verify my information.

### Story Points
3

### Branch
`feature/US-09-resident-profile-portal`

### Tasks
- Build resident portal login page.
- Implement profile view screen.
- Enforce data isolation.
- Display readable profile data.
- Update evidence.

### Acceptance Criteria
- Residents view only their own profile.
- Other residents' data is inaccessible.
- Displayed data matches beneficiary record.
- Completed work stays within scope.

### Suggested Files
- `backend/apps/beneficiaries/views.py`
- `backend/apps/beneficiaries/serializers.py`
- `backend/apps/users/permissions.py`
- `frontend/src/pages/resident/Profile.jsx`
- `frontend/src/components/common/ProtectedRoute.jsx`
- `frontend/src/App.jsx`

### Suggested Commit
`US-09: add resident profile portal`

## US-10 Resident Portal Transparency

### Title
Resident Views Ranking Position, Weighted Score, and Evaluation Criteria

### User Story
As a resident, I want to see my ranking position, weighted score, and evaluation criteria, so that I understand how I was assessed.

### Story Points
5

### Branch
`feature/US-10-resident-ranking-transparency`

### Tasks
- Build ranking transparency screen.
- Display ranking, score, criteria breakdown.
- Restrict view to own data.
- Use human-readable criteria labels.
- Update evidence.

### Acceptance Criteria
- Ranking, score, and breakdown are shown.
- Scores match computed results.
- Other residents' ranking data is inaccessible.
- Completed work stays within scope.

### Suggested Files
- `backend/apps/scoring/views.py`
- `backend/apps/scoring/urls.py`
- `backend/apps/cycles/views.py`
- `backend/apps/cycles/serializers.py`
- `frontend/src/api/scoring.js`
- `frontend/src/pages/resident/MyScore.jsx`

### Suggested Commit
`US-10: show resident ranking transparency`

## US-11 Resident Portal Participation History

### Title
Resident Views Complete TUPAD Participation History Across All Cycles

### User Story
As a resident, I want to view my complete TUPAD participation history, so that I can track the programs I participated in.

### Story Points
3

### Branch
`feature/US-11-resident-participation-history`

### Tasks
- Build participation history screen.
- Query participation records by resident.
- Show project name, days worked, period.
- Restrict to own records.
- Update evidence.

### Acceptance Criteria
- Past participation records are displayed.
- Records are organized per cycle.
- Other residents' history is inaccessible.
- Completed work stays within scope.

### Suggested Files
- `backend/apps/cycles/views.py`
- `backend/apps/cycles/serializers.py`
- `backend/apps/cycles/urls.py`
- `frontend/src/api/cycles.js`
- `frontend/src/pages/resident/ParticipationHistory.jsx`

### Suggested Commit
`US-11: show resident participation history`

## US-12 Reporting

### Title
Generate Ranked Participant Report per Program Cycle

### User Story
As a barangay official, I want to generate a ranked participant report per program cycle, so that selection decisions are documented.

### Story Points
5

### Branch
`feature/US-12-reporting`

### Tasks
- Build report generation interface.
- Compile names, scores, rankings.
- Format report for presentation/export.
- Restrict report generation to authorized users.
- Update evidence.

### Acceptance Criteria
- Report is generated for selected cycle.
- Report includes names, scores, ranking positions.
- Report is presentable.
- Only authorized users can generate reports.

### Suggested Files
- `backend/apps/reports/views.py`
- `backend/apps/reports/urls.py`
- `backend/apps/reports/apps.py`
- `frontend/src/api/reports.js`
- `frontend/src/pages/reports/ReportsPage.jsx`

### Suggested Commit
`US-12: generate ranked participant reports`

## US-13 User Management

### Title
Manage User Accounts and Assign Roles for Access Control

### User Story
As a barangay administrator, I want to manage user accounts and assign roles, so that access control is maintained.

### Story Points
5

### Branch
`feature/US-13-user-management`

### Tasks
- Build user management interface.
- Implement role assignment.
- Enforce RBAC.
- Restrict management to admin role.
- Update evidence.

### Acceptance Criteria
- Admins can create, update, deactivate accounts.
- Accounts have roles.
- RBAC is enforced.
- Non-admins cannot access user management.

### Suggested Files
- `backend/apps/users/models.py`
- `backend/apps/users/serializers.py`
- `backend/apps/users/views.py`
- `backend/apps/users/urls.py`
- `backend/apps/users/permissions.py`
- `backend/apps/users/migrations/`
- `frontend/src/api/users.js`
- `frontend/src/pages/admin/UserManagement.jsx`

### Suggested Commit
`US-13: add user management`

## US-14 Search and Filter

### Title
Search and Filter Beneficiary Records for Quick Resident Lookup

### User Story
As a barangay official, I want to search and filter beneficiary records, so that I can quickly locate specific residents.

### Story Points
3

### Branch
`feature/US-14-search-filter`

### Tasks
- Implement search by resident name.
- Add participation status filter.
- Add score range filter.
- Ensure accurate and performant results.
- Update evidence.

### Acceptance Criteria
- Search returns accurate results.
- Participation status filter works.
- Score range filter works.
- Empty states are readable.

### Suggested Files
- `backend/apps/beneficiaries/views.py`
- `backend/apps/beneficiaries/serializers.py`
- `frontend/src/api/beneficiaries.js`
- `frontend/src/pages/official/BeneficiaryList.jsx`

### Suggested Commit
`US-14: add beneficiary search and filters`

## Example Git Commands

Use these commands after editing only the relevant user-story files.

```text
git checkout -b feature/US-01-authentication
git add backend/apps/users/views.py backend/apps/users/authentication.py backend/apps/users/serializers.py backend/apps/users/urls.py frontend/src/context/AuthContext.jsx frontend/src/api/auth.js frontend/src/api/axios.js frontend/src/pages/auth/Login.jsx
git commit -m "US-01: implement secure authentication"
git push -u origin feature/US-01-authentication
```

For documentation-only updates:

```text
git checkout -b docs/user-story-commit-guide
git add GITHUB_ISSUE_BREAKDOWN.md docs/USER_STORY_COMMIT_GUIDE.md
git commit -m "docs: add user story commit guide"
git push -u origin docs/user-story-commit-guide
```

## Pull Request Template

```md
## User Story

Tracking ID:

## Summary

-

## Acceptance Criteria

- [ ]
- [ ]
- [ ]

## Testing

- [ ] `python manage.py check`
- [ ] `python manage.py test`
- [ ] `npm run build`

## Notes

Any migration, setup, or deployment notes.
```
