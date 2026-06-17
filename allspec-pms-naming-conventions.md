# AllSpec PMS Naming Conventions

> Shared naming conventions for the AllSpec Production Management System project.  
> Audience: Adrian, Gina, and any developer contributing to the PMS codebase.

---

## 1. Purpose

This document defines the naming conventions we should follow across the PMS project so the codebase stays consistent, readable, and maintainable.

The PMS project uses:

- `pnpm` workspaces
- Next.js 15
- React 19
- NestJS
- PostgreSQL / Supabase
- Microsoft Entra ID authentication
- RBAC + PostgreSQL RLS
- Domain-Driven Design with bounded context modules

Because the system is split into frontend, backend, shared packages, database migrations, and infrastructure, consistent naming is important. Good naming reduces confusion, makes reviews easier, and helps new developers understand where things belong.

---

## 2. General Naming Principles

Use names that are:

1. **Clear**
   - Prefer `jobStatus` over `statusValue`.
   - Prefer `updateJobStatus` over `handleUpdate`.

2. **Domain-driven**
   - Use AllSpec business language: `Job`, `Fabrication`, `MdrItem`, `TruckRun`, `ProcurementLine`.
   - Avoid generic technical names when a domain name exists.

3. **Consistent**
   - If we call it `Job` in the domain, do not call it `Project`, `WorkItem`, or `Order` elsewhere unless there is a real distinction.

4. **Specific**
   - Prefer `jobDetailPage` over `pageData`.
   - Prefer `createAuditEvent` over `logThing`.

5. **Boring**
   - Avoid clever abbreviations.
   - Avoid unclear names like `data`, `item`, `thing`, `obj`, `temp`, unless the scope is very small.

---

## 3. Domain Language

Use the following domain names consistently.

| Concept | Preferred Name | Avoid |
|---|---|---|
| Main production record | `Job` | `Project`, `Order`, `Task`, `WorkItem` |
| Job status | `JobStatus` | `Status`, `Stage`, `State` by itself |
| Job status transition | `JobStatusTransition` | `StatusChange` unless informal |
| Audit record | `AuditEvent` | `Log`, `HistoryItem`, `ActivityLog` |
| Fabrication record | `FabRecord` | `FabricationData`, `FabInfo` |
| Procurement line | `ProcurementLine` | `MaterialItem`, `ProcLine` |
| Supplier | `Supplier` | `Vendor` unless subcontract-specific |
| Subcontract operation | `SubcontractOp` | `SubcontractItem`, `VendorTask` |
| MDR checklist item | `MdrItem` | `DocumentItem`, `QualityItem` |
| Truck run | `TruckRun` | `DispatchItem`, `DeliveryRun` |
| Saved report/filter view | `SavedView` | `FilterPreset`, `ReportView` |
| Application user | `AppUser` | `User`, `Account` |

### Acronyms

Use the following casing:

| Term | TypeScript Class/Type | Variable/Property | Database |
|---|---|---|---|
| MDR | `MdrItem` | `mdrItem`, `mdrDue` | `mdr_item`, `mdr_due` |
| RLS | `RlsPolicy` | `rlsPolicy` | `rls_policy` |
| RBAC | `RbacPolicy` | `rbacPolicy` | `rbac_policy` |
| OIDC | `OidcConfig` | `oidcConfig` | `oidc_config` |
| QA | `QaChecklist` | `qaChecklist` | `qa_checklist` |
| NDT | `NdtRequired` | `ndtRequired` | `ndt_required` |

Use PascalCase for type names and camelCase for variables, even when the acronym is commonly uppercase.

Good:

```ts
type MdrItem = {
  mdrDue: Date;
  ndtRequired: boolean;
};
```

Avoid:

```ts
type MDRItem = {
  MDRDue: Date;
  NDTRequired: boolean;
};
```

---

## 4. Repository and Folder Naming

Use lowercase kebab-case for folders unless the framework requires otherwise.

Good:

```txt
apps/
  web/
  api/

packages/
  domain/
  contracts/
  auth/
  ui/
  db/

infra/
  cloud-run/
  ci/
  infrastructure-as-code/
```

For bounded contexts inside apps or packages, use lowercase kebab-case:

```txt
apps/api/src/modules/projects/
apps/api/src/modules/fabrication/
apps/api/src/modules/quality-mdr/
apps/api/src/modules/procurement/
apps/api/src/modules/subcontract/
apps/api/src/modules/logistics/
apps/api/src/modules/reporting/
apps/api/src/modules/identity-access/
```

Avoid mixing styles:

```txt
QualityMDR/
quality_mdr/
qualityMdr/
```

---

## 5. Bounded Context Naming

The project should be organized around bounded contexts.

Use these canonical context names:

| Context | Folder Name | Schema Name | Module Name |
|---|---|---|---|
| Projects | `projects` | `projects` | `ProjectsModule` |
| Fabrication | `fabrication` | `fabrication` | `FabricationModule` |
| Procurement | `procurement` | `procurement` | `ProcurementModule` |
| Subcontract | `subcontract` | `subcontract` | `SubcontractModule` |
| Quality / MDR | `quality-mdr` | `quality_mdr` | `QualityMdrModule` |
| Logistics | `logistics` | `logistics` | `LogisticsModule` |
| Reporting | `reporting` | `reporting` | `ReportingModule` |
| Identity & Access | `identity-access` | `identity` | `IdentityAccessModule` |

Frontend routes can use user-friendly names, but keep them close to the domain:

```txt
/jobs
/jobs/[jobId]
/procurement
/quality-mdr
/dispatch
/reports
```

---

## 6. TypeScript Naming

### Files

Use kebab-case for TypeScript file names.

Good:

```txt
job.entity.ts
job-status.enum.ts
job-status-transition.service.ts
audit-event.entity.ts
create-job.dto.ts
update-job-status.dto.ts
job.repository.ts
```

Avoid:

```txt
JobEntity.ts
jobEntity.ts
job_entity.ts
```

### Classes

Use PascalCase.

```ts
export class Job {}
export class AuditEvent {}
export class UpdateJobStatusService {}
export class JobsController {}
export class JobsModule {}
```

### Interfaces

Use PascalCase. Do not prefix with `I`.

Good:

```ts
export interface JobRepository {}
export interface AuditEventWriter {}
```

Avoid:

```ts
export interface IJobRepository {}
```

### Types

Use PascalCase.

```ts
export type JobSummary = {
  id: string;
  jobNo: string;
  status: JobStatus;
};
```

### Variables and Functions

Use camelCase.

```ts
const jobId = params.jobId;
const currentStatus = job.status;

function updateJobStatus() {}
function createAuditEvent() {}
function canTransitionJobStatus() {}
```

### Constants

Use `SCREAMING_SNAKE_CASE` only for true constants.

```ts
export const MAX_JOB_LIST_PAGE_SIZE = 100;
export const DEFAULT_JOB_LIST_PAGE_SIZE = 25;
```

For maps/config objects, PascalCase or camelCase is fine depending on usage:

```ts
export const jobStatusLabels = {
  PROCUREMENT: 'Procurement',
  IN_PRODUCTION: 'In Production',
};
```

### Enums

Use PascalCase for enum names and SCREAMING_SNAKE_CASE for values.

```ts
export enum JobStatus {
  PROCUREMENT = 'procurement',
  IN_PRODUCTION = 'in_production',
  SUBCONTRACTOR = 'subcontractor',
  ASSEMBLY = 'assembly',
  PENDING_INSPECTION = 'pending_inspection',
  EXPEDITING = 'expediting',
  READY_FOR_DISPATCH = 'ready_for_dispatch',
  DELIVERED_MDR_DUE = 'delivered_mdr_due',
  MDR_SUBMITTED = 'mdr_submitted',
  MDR_NOT_REQUIRED = 'mdr_not_required',
}
```

Use database-safe string values. These should map cleanly to PostgreSQL enum values.

---

## 7. Backend Naming: NestJS

### Modules

Use plural module names for business resources.

```txt
projects.module.ts
fabrication.module.ts
procurement.module.ts
quality-mdr.module.ts
```

```ts
export class ProjectsModule {}
export class QualityMdrModule {}
```

### Controllers

Use plural resource names.

```ts
@Controller('jobs')
export class JobsController {}
```

Good routes:

```txt
GET    /jobs
GET    /jobs/:jobId
PATCH  /jobs/:jobId/status
GET    /jobs/:jobId/audit-events
```

Avoid:

```txt
GET /getJobs
POST /changeStatus
GET /jobDetails
```

REST endpoints should describe resources, not actions, unless the action is a true domain command.

### Services

Name services by responsibility.

Good:

```ts
JobsService
JobStatusTransitionService
AuditEventService
JobImportService
```

Avoid vague names:

```ts
HelperService
CommonService
DataService
ManagerService
```

### DTOs

Use the action/resource pattern:

```txt
create-job.dto.ts
update-job.dto.ts
update-job-status.dto.ts
job-list-query.dto.ts
job-response.dto.ts
```

```ts
export class CreateJobDto {}
export class UpdateJobStatusDto {}
export class JobListQueryDto {}
export class JobResponseDto {}
```

### Guards

Use clear security names.

```txt
entra-auth.guard.ts
rbac.guard.ts
csrf.guard.ts
```

```ts
export class EntraAuthGuard {}
export class RbacGuard {}
```

### Policies

Use capability-based names.

```ts
canReadJob
canCreateJob
canUpdateJob
canUpdateJobStatus
canReadAuditLog
```

Avoid names that hide the actual permission:

```ts
hasAccess
isAllowed
checkPermission
```

---

## 8. Frontend Naming: Next.js and React

### Routes

Use lowercase kebab-case route segments.

```txt
app/jobs/page.tsx
app/jobs/[jobId]/page.tsx
app/quality-mdr/page.tsx
app/production-meeting/page.tsx
app/weekly-report/page.tsx
```

### Components

Use PascalCase for component names.

```tsx
<JobListTable />
<JobStatusBadge />
<JobDetailHeader />
<JobActivityTimeline />
<UpdateJobStatusDialog />
```

### Component Files

Use kebab-case file names.

```txt
job-list-table.tsx
job-status-badge.tsx
job-detail-header.tsx
job-activity-timeline.tsx
update-job-status-dialog.tsx
```

### Hooks

Use camelCase and start with `use`.

```ts
useJobs()
useJobDetail(jobId)
useUpdateJobStatus()
useCurrentUser()
```

### Server Actions / API Client Functions

Use verb-first names.

```ts
getJobs()
getJobById()
updateJobStatus()
getJobAuditEvents()
```

### UI State

Use descriptive boolean names.

Good:

```ts
const isLoading = true;
const isSavingStatus = false;
const hasAuditEvents = auditEvents.length > 0;
const canUpdateStatus = permissions.canUpdateJobStatus;
```

Avoid:

```ts
const loading = true;
const flag = false;
const allowed = true;
```

---

## 9. Database Naming: PostgreSQL / Supabase

### Schemas

Use snake_case.

```sql
projects
fabrication
procurement
subcontract
quality_mdr
logistics
reporting
identity
```

### Tables

Use singular snake_case table names.

Good:

```sql
projects.job
projects.job_schedule
identity.app_user
identity.audit_event
fabrication.fab_record
quality_mdr.mdr_item
procurement.procurement_line
procurement.supplier
subcontract.subcontract_op
logistics.truck_run
reporting.saved_view
```

Avoid plural table names:

```sql
jobs
users
audit_events
```

Reason: singular table names align more closely with entity names and make DDD mapping easier.

### Columns

Use snake_case.

```sql
job_no
client_po
project_manager_id
coordinator_id
fabrication_due
forecast_completion
dispatch_date
created_at
updated_at
created_by
```

### Primary Keys

Use `id` for primary keys.

```sql
id uuid primary key
```

### Foreign Keys

Use `<referenced_entity>_id`.

```sql
job_id
client_id
actor_id
owner_id
supplier_id
vendor_id
responsible_id
```

### Timestamps

Use consistent timestamp names.

```sql
created_at
updated_at
deleted_at
last_login_at
```

For audit events, use:

```sql
at
```

This matches the proposed `AuditEvent` model, but `created_at` is also acceptable if the team prefers global consistency. Choose one and stay consistent.

### Booleans

Use names that read naturally as true/false.

Good:

```sql
is_guest
is_disabled
is_required
has_mtc
is_oversize
is_completed
```

Avoid:

```sql
guest
disabled
required
mtc
oversize
completed
```

### Enum Values

Use lowercase snake_case.

```sql
procurement
in_production
ready_for_dispatch
mdr_submitted
```

Avoid display labels in the database:

```sql
'In Production'
'Ready for Dispatch'
```

Display labels belong in frontend mapping functions.

---

## 10. Migration Naming

Use timestamped kebab-case or snake_case migration names.

Preferred:

```txt
202606150001_create_identity_schema.sql
202606150002_create_projects_schema.sql
202606150003_create_job_status_enum.sql
202606150004_create_job_table.sql
202606150005_create_audit_event_table.sql
202606150006_add_job_rls_policies.sql
```

Each migration name should explain what it does.

Avoid vague names:

```txt
migration1.sql
tables.sql
updates.sql
fix.sql
```

---

## 11. RLS Policy Naming

Use a consistent pattern:

```txt
<action>_<table>_<role_or_scope>
```

Examples:

```sql
read_job_for_authenticated_users
update_job_for_project_managers
read_audit_event_for_directors
read_mdr_item_for_qa
update_truck_run_for_logistics
```

For fail-closed security, never create broad policy names like:

```sql
allow_all
full_access
temp_policy
```

---

## 12. Audit Event Naming

### Audit Actions

Use a small enum of audit actions.

```ts
export enum AuditAction {
  CREATE = 'create',
  UPDATE = 'update',
  DELETE = 'delete',
  TRANSITION = 'transition',
  UPLOAD = 'upload',
}
```

### Audit Entity Names

Use the TypeScript entity name as the audit entity value.

Good:

```ts
entity: 'Job'
entity: 'MdrItem'
entity: 'ProcurementLine'
entity: 'TruckRun'
```

Avoid:

```ts
entity: 'jobs'
entity: 'job_table'
entity: 'project'
```

### Audit Event Function Names

```ts
createAuditEvent()
recordJobStatusTransition()
recordEntityUpdate()
```

---

## 13. API Response Naming

Use camelCase in JSON responses.

Good:

```json
{
  "id": "uuid",
  "jobNo": "250656",
  "clientPo": "8344-9003",
  "status": "in_production",
  "fabricationDue": "2026-11-20",
  "fabPct": 0.8,
  "weldPct": 0.65
}
```

Avoid snake_case in API responses unless the team explicitly decides to expose database shape directly.

Reason: TypeScript frontend code should consume camelCase naturally.

---

## 14. Test Naming

### Test Files

Use `.spec.ts` for unit tests.

```txt
job-status-transition.service.spec.ts
audit-event.service.spec.ts
jobs.controller.spec.ts
```

Use `.e2e-spec.ts` for end-to-end tests.

```txt
jobs.e2e-spec.ts
auth.e2e-spec.ts
```

### Test Descriptions

Use behavior-focused names.

Good:

```ts
it('creates an audit event when job status changes', async () => {});
it('rejects invalid job status transitions', async () => {});
it('prevents unauthenticated users from reading jobs', async () => {});
```

Avoid implementation-focused names:

```ts
it('calls repo method', async () => {});
it('works', async () => {});
```

---

## 15. Branch Naming

Use this pattern:

```txt
<type>/<short-description>
```

Types:

```txt
feature/
fix/
refactor/
chore/
docs/
test/
migration/
```

Examples:

```txt
feature/jobs-list
feature/job-detail-page
feature/update-job-status
feature/audit-log
feature/entra-auth
migration/create-job-table
fix/status-update-validation
docs/naming-conventions
```

Avoid:

```txt
adrian-work
gina-stuff
changes
final
new-branch
```

---

## 16. Commit Naming

Use conventional commits.

Format:

```txt
type(scope): summary
```

Examples:

```txt
feat(auth): add Entra login flow
feat(jobs): add jobs list endpoint
feat(jobs): add job detail page
feat(audit): record status transitions
fix(jobs): validate invalid status updates
refactor(domain): move job status enum to shared package
docs(project): add naming conventions
test(audit): cover audit event creation
```

Common types:

```txt
feat
fix
refactor
docs
test
chore
ci
build
```

Keep commits small and focused.

---

## 17. Pull Request Naming

Use a clear title that explains the value.

Good:

```txt
feat(jobs): add jobs list page and API endpoint
feat(audit): show job activity timeline
fix(auth): reject unauthenticated API requests
```

Avoid:

```txt
Updates
PMS changes
Gina work
Final changes
```

PR descriptions should include:

```md
## What changed

## Why

## How to test

## Screenshots

## Notes / risks
```

---

## 18. Environment Variable Naming

Use uppercase snake_case.

```txt
DATABASE_URL
SUPABASE_URL
SUPABASE_SERVICE_ROLE_KEY
ENTRA_CLIENT_ID
ENTRA_CLIENT_SECRET
ENTRA_TENANT_ID
NEXT_PUBLIC_APP_URL
API_BASE_URL
```

Only expose frontend-safe variables with `NEXT_PUBLIC_`.

Never expose secrets with `NEXT_PUBLIC_`.

Bad:

```txt
NEXT_PUBLIC_SUPABASE_SERVICE_ROLE_KEY
NEXT_PUBLIC_ENTRA_CLIENT_SECRET
```

---

## 19. Error Naming

Use domain-specific error classes.

```ts
JobNotFoundError
InvalidJobStatusTransitionError
UnauthorizedJobAccessError
AuditEventWriteError
```

Avoid generic errors when the failure is domain-specific:

```ts
BadError
DataError
SomethingWentWrongError
```

Frontend error messages should be user-friendly:

```txt
You do not have permission to update this job.
This job could not be found.
This status change is not allowed.
```

---

## 20. Recommended MVP Naming Checklist

For the first MVP, use these names exactly unless there is a strong reason not to.

### Backend

```txt
apps/api/src/modules/projects/
  projects.module.ts
  jobs.controller.ts
  jobs.service.ts
  job.repository.ts
  dto/
    job-list-query.dto.ts
    job-response.dto.ts
    update-job-status.dto.ts

apps/api/src/modules/identity-access/
  identity-access.module.ts
  app-user.entity.ts
  audit-event.entity.ts
  audit-event.service.ts
  guards/
    entra-auth.guard.ts
    rbac.guard.ts
```

### Shared Packages

```txt
packages/domain/src/projects/
  job.entity.ts
  job-status.enum.ts
  job-status-transition.ts

packages/contracts/src/jobs/
  job-response.schema.ts
  update-job-status.schema.ts
  job-list-query.schema.ts

packages/auth/src/
  rbac-policy.ts
  roles.ts
  permissions.ts
```

### Frontend

```txt
apps/web/src/app/jobs/
  page.tsx

apps/web/src/app/jobs/[jobId]/
  page.tsx

apps/web/src/components/jobs/
  job-list-table.tsx
  job-status-badge.tsx
  job-detail-header.tsx
  update-job-status-dialog.tsx
  job-activity-timeline.tsx
```

### Database

```txt
projects.job
identity.app_user
identity.audit_event
```

### API Routes

```txt
GET    /jobs
GET    /jobs/:jobId
PATCH  /jobs/:jobId/status
GET    /jobs/:jobId/audit-events
```

---

## 21. Final Rule

When naming something, ask:

> Would another developer understand what this is without opening the file?

If the answer is no, choose a clearer name.
