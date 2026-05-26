# GitHub Issue Breakdown

Use this as your guide when creating GitHub Issues, branches, commits, or pull requests. Each user story can become one issue. For easier review, push work by sprint or by user story.

## Recommended Workflow

1. Create one GitHub Issue per tracking ID, for example `US-01 Authentication`.
2. Create a branch using the suggested branch name.
3. Commit only the files related to that user story when possible.
4. Open a pull request linked to the issue.
5. Verify the acceptance checklist before merging.

Suggested branch format:

```text
feature/US-01-authentication
feature/US-02-beneficiary-management
fix/US-06-daily-participation
```

## Push Order

Follow this order because some stories depend on earlier modules:

1. Sprint 1: `US-01`, `US-02`, `US-03`
2. Sprint 2: `US-05`, `US-04`, `US-06`
3. Sprint 3: `US-07`, `US-08`, `US-09`, `US-10`, `US-11`
4. Sprint 4: `US-12`, `US-13`, `US-14`

## Sprint 1

### US-01 - Authentication

Branch:

```text
feature/US-01-authentication
```

Goal:

Allow authorized barangay users to log in securely.

Scope:

- Login endpoint
- Logout endpoint
- Token refresh
- Secure session/cookie handling
- Role-based redirect and route protection

Acceptance Checklist:

- Valid credentials allow login.
- Invalid credentials are rejected.
- Auth cookies/session are created securely.
- Protected pages cannot be accessed without login.
- Users are routed based on role.

Suggested Files:

- `backend/apps/users/views.py`
- `backend/apps/users/authentication.py`
- `backend/apps/users/serializers.py`
- `backend/apps/users/urls.py`
- `frontend/src/context/AuthContext.jsx`
- `frontend/src/api/auth.js`
- `frontend/src/api/axios.js`
- `frontend/src/pages/auth/Login.jsx`

### US-02 - Beneficiary Management

Branch:

```text
feature/US-02-beneficiary-management
```

Goal:

Allow barangay officials to encode and manage resident socio-economic and welfare profiles.

Scope:

- Resident profile create/edit/view
- Required field validation
- Structured address and household links
- Duplicate resident detection
- Household and family relationship support

Acceptance Checklist:

- Required fields are validated.
- Data is saved correctly.
- Duplicate resident entries are flagged.
- Edit/view pages show the saved profile clearly.
- Household-related fields remain linked correctly.

Suggested Files:

- `backend/apps/beneficiaries/models.py`
- `backend/apps/beneficiaries/serializers.py`
- `backend/apps/beneficiaries/views.py`
- `backend/apps/beneficiaries/urls.py`
- `frontend/src/pages/official/BeneficiaryForm.jsx`
- `frontend/src/pages/official/BeneficiaryList.jsx`
- `frontend/src/pages/official/BeneficiaryDetail.jsx`
- `frontend/src/pages/official/HouseholdManagement.jsx`

### US-03 - Criteria Management

Branch:

```text
feature/US-03-criteria-management
```

Goal:

Allow authorized users to manage scoring criteria and weights.

Scope:

- Criteria create/edit/deactivate
- Weight validation
- Authorized access only
- Audit logging for changes

Acceptance Checklist:

- Authorized users can add criteria.
- Authorized users can edit criteria and weights.
- Authorized users can deactivate criteria.
- Criteria changes are recorded in the audit trail.
- Unauthorized users cannot manage criteria.

Suggested Files:

- `backend/apps/criteria/models.py`
- `backend/apps/criteria/serializers.py`
- `backend/apps/criteria/views.py`
- `frontend/src/pages/admin/CriteriaManagement.jsx`

## Sprint 2

### US-05 - Program Cycle Management

Branch:

```text
feature/US-05-program-cycles
```

Goal:

Create separate TUPAD cycles with application period and work period tracking.

Scope:

- Program cycle create/list/detail
- Unique cycle records
- Application start/end dates
- TUPAD work start/end dates
- Cycle-linked applicants, rankings, and participation

Acceptance Checklist:

- Each cycle has a unique record.
- Application period is stored.
- Work period is stored.
- Rankings link to the correct cycle.
- Participation records link to the correct cycle.

Suggested Files:

- `backend/apps/cycles/models.py`
- `backend/apps/cycles/serializers.py`
- `backend/apps/cycles/views.py`
- `frontend/src/pages/official/CycleList.jsx`
- `frontend/src/pages/official/CycleDetail.jsx`

### US-04 - Scoring and Ranking

Branch:

```text
feature/US-04-scoring-ranking
```

Goal:

Automatically rank residents using weighted criteria per program cycle.

Scope:

- Score computation
- Ranking generation
- Tie-breaking
- Prioritization of residents without prior participation
- Ranking audit logs

Acceptance Checklist:

- Scores are computed from active criteria.
- Residents are ranked highest to lowest score.
- Tie-breaking is applied.
- Residents without prior cycle participation are prioritized in ties.
- Ranking output is linked to the selected cycle.

Suggested Files:

- `backend/apps/scoring/engine.py`
- `backend/apps/scoring/views.py`
- `backend/apps/scoring/serializers.py`
- `frontend/src/pages/official/ScoringRanking.jsx`
- `frontend/src/pages/official/CycleDetail.jsx`

### US-06 - Participation Recording

Branch:

```text
feature/US-06-participation-recording
```

Goal:

Record traceable TUPAD participation and daily attendance for selected residents.

Scope:

- Participation container per resident/cycle
- Daily attendance current-date only
- Work-period validation
- Photo proof support
- Insert-only daily records
- Days worked computed from present daily records

Acceptance Checklist:

- Records link to resident profile and program cycle.
- Project name is stored.
- Participation period is linked to the cycle work period.
- Daily attendance can be recorded only for the current date.
- Attendance cannot be modified after saving.
- Photo proof can be attached.
- Audit/history remains traceable.

Suggested Files:

- `backend/apps/cycles/models.py`
- `backend/apps/cycles/serializers.py`
- `backend/apps/cycles/views.py`
- `frontend/src/pages/official/ParticipationRecord.jsx`
- `frontend/src/pages/official/BeneficiaryDetail.jsx`
- `frontend/src/pages/resident/ParticipationHistory.jsx`

## Sprint 3

### US-07 - Audit Trail

Branch:

```text
feature/US-07-audit-trail
```

Goal:

Allow officials to view system activity logs for accountability.

Scope:

- Audit log model
- Activity logging
- Audit list page
- Date/action filters
- Insert-only audit protection

Acceptance Checklist:

- Logs capture user actions.
- Logs include timestamps.
- Logs include target record details where applicable.
- Audit entries cannot be modified or deleted.
- Officials can view audit trail records.

Suggested Files:

- `backend/apps/audit/models.py`
- `backend/apps/audit/views.py`
- `backend/apps/audit/serializers.py`
- `frontend/src/pages/official/AuditTrail.jsx`

### US-08 - Resident Account

Branch:

```text
feature/US-08-resident-account
```

Goal:

Create resident accounts linked to existing beneficiary records.

Scope:

- Resident user role
- Beneficiary-account linking
- Account creation validation
- Resident-only data restrictions

Acceptance Checklist:

- Resident account creation requires an existing beneficiary record.
- Resident account is linked to one beneficiary.
- Resident accounts can access only their own data.
- Staff/admin roles remain separate.

Suggested Files:

- `backend/apps/users/models.py`
- `backend/apps/users/serializers.py`
- `backend/apps/users/views.py`
- `frontend/src/pages/admin/UserManagement.jsx`

### US-09 - Resident Portal Profile

Branch:

```text
feature/US-09-resident-profile-portal
```

Goal:

Allow residents to view their own profile and welfare data.

Scope:

- Resident profile endpoint restrictions
- Resident profile UI
- Read-only profile display

Acceptance Checklist:

- Residents can view only their own profile.
- Other residents' data is not accessible.
- Current socio-economic and welfare data is displayed.

Suggested Files:

- `backend/apps/beneficiaries/views.py`
- `backend/apps/beneficiaries/serializers.py`
- `frontend/src/pages/resident/Profile.jsx`

### US-10 - Resident Portal Transparency

Branch:

```text
feature/US-10-resident-ranking-transparency
```

Goal:

Allow residents to see their own ranking position, weighted score, and criteria breakdown.

Scope:

- Resident ranking lookup
- Criteria breakdown display
- Own-record access restriction

Acceptance Checklist:

- Resident sees only their own ranking.
- Ranking position is displayed.
- Total weighted score is displayed.
- Criteria breakdown is displayed.
- Other residents' ranking data is not accessible.

Suggested Files:

- `backend/apps/scoring/views.py`
- `backend/apps/cycles/views.py`
- `frontend/src/pages/resident/MyScore.jsx`

### US-11 - Resident Portal Participation History

Branch:

```text
feature/US-11-resident-participation-history
```

Goal:

Allow residents to view their full TUPAD participation history.

Scope:

- Participation records by resident
- Cycle-based history display
- Daily attendance display
- Photo links where available

Acceptance Checklist:

- All past participation records for the resident are displayed.
- Records are grouped or identifiable by cycle.
- Daily attendance records are visible.
- Resident cannot access another resident's history.

Suggested Files:

- `backend/apps/cycles/views.py`
- `backend/apps/cycles/serializers.py`
- `frontend/src/pages/resident/ParticipationHistory.jsx`

## Sprint 4

### US-12 - Reporting

Branch:

```text
feature/US-12-reporting
```

Goal:

Generate Excel reports for program cycle decisions and operational records.

Scope:

- Cycle ranking report
- Beneficiary masterlist
- Household report
- Participation history report
- Audit trail report
- Reports page design

Acceptance Checklist:

- A ranked participant report can be generated for a selected cycle.
- Report includes resident names.
- Report includes scores.
- Report includes ranking positions.
- Reports clearly show purpose and data source.

Suggested Files:

- `backend/apps/reports/views.py`
- `backend/apps/reports/urls.py`
- `frontend/src/pages/reports/ReportsPage.jsx`
- `frontend/src/api/reports.js`

### US-13 - User Management

Branch:

```text
feature/US-13-user-management
```

Goal:

Allow administrators to manage accounts and assign roles.

Scope:

- Create user
- Update user
- Deactivate user
- Role assignment
- Staff fields
- Password hashing/reset

Acceptance Checklist:

- Admins can create accounts.
- Admins can update accounts.
- Admins can deactivate accounts.
- Duplicate usernames are prevented.
- Roles restrict access by user type.
- Passwords are hashed, not stored as plain text.

Suggested Files:

- `backend/apps/users/models.py`
- `backend/apps/users/serializers.py`
- `backend/apps/users/views.py`
- `frontend/src/pages/admin/UserManagement.jsx`

### US-14 - Search and Filter

Branch:

```text
feature/US-14-search-filter
```

Goal:

Help officials quickly locate beneficiary records.

Scope:

- Name search
- Participation status filter
- Score range filter
- Responsive list UI

Acceptance Checklist:

- Search returns results by resident name.
- Filter by participation status works.
- Filter by score range works.
- Empty states are readable.

Suggested Files:

- `backend/apps/beneficiaries/views.py`
- `backend/apps/beneficiaries/serializers.py`
- `frontend/src/pages/official/BeneficiaryList.jsx`

## Suggested Pull Request Template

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

## Suggested Commit Message Format

```text
US-01: implement secure authentication
US-02: add beneficiary profile validation
US-06: record daily attendance for current work date
US-12: improve reports page and Excel exports
```
