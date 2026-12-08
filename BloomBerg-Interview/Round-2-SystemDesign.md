# Round 2 — Coding / System Design and Behavioural Interview

## 1. System design question

**Design a service that allows accounting firms to upload trial balance files in CSV or Excel format, containing up to 500,000 rows.**

### Requirements
- Upload CSV and XLSX files; validate schema, mandatory fields and accounting rules.
- Asynchronous processing, progress tracking, downloadable error reports and upload history.
- Multi-tenant access control, encryption, auditability, scalability and fault tolerance.
- Clarify concurrent uploads, latency targets, correction workflow and whether partial acceptance is allowed.

### Capacity estimation (assumptions)
- 200 bytes per row × 500,000 rows = approximately 100 MB per CSV.
- 5,000 rows per batch = 100 batches per maximum-sized file.
- 1,000 maximum-sized uploads/day = approximately 100 GB/day.
- Excel compressed size and parser memory requirements may differ.

### High-level architecture

```mermaid
flowchart TD
    U[Accounting firm UI] --> A[API Gateway / Authentication]
    A --> S[Upload Service]
    S --> M[(Job Metadata DB)]
    S -->|Presigned URL| U
    U -->|Direct multipart upload| O[(Object Storage)]
    O -->|Upload completed| Q[Message Queue]
    Q --> W[Processing Workers]
    W -->|Stream file| O
    W --> D[(Staging / Accounting DB)]
    W --> M
    M -->|Transactional outbox| N[Notification Service]
    N -->|SSE / Email / Webhook| U
```

### Processing approach
1. Authenticate and authorize the user; create an upload job and issue a short-lived presigned URL.
2. Upload directly to object storage using resumable multipart upload.
3. Verify upload completion, object identity, size and checksum; enqueue the job reliably.
4. Claim the job atomically; stream CSV or XLSX using bounded memory.
5. Validate and bulk-insert batches of 5,000 rows into staging. Persist checkpoints transactionally.
6. Capture invalid rows and generate a downloadable error report.
7. Reconcile debit and credit totals using decimal arithmetic.
8. Atomically publish the validated trial balance and mark the job completed; notify the user.

Assume strict financial consistency: do not publish partially valid files unless business requirements explicitly permit it. Scale workers horizontally across files; partition individual files only at safe record boundaries. Time complexity O(N); batch memory O(B), excluding parser-specific overhead.

### APIs
| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/uploads` | Create job and presigned URL |
| GET | `/uploads/{id}` | Job status and progress |
| GET | `/uploads/{id}/errors` | Authorized error report |
| GET | `/trial-balances/{id}` | Retrieve published data |

### Database design
- `upload_jobs`: job_id, tenant_id, idempotency_key, object_version, status, total_rows, processed_rows, failed_rows, checkpoint, worker_id, lease_expiry, fencing_token, retry_count, created_at.
- `trial_balance_entries`: entry_id, tenant_id, job_id, row_number, account_code, account_name, debit DECIMAL(20,4), credit DECIMAL(20,4).
- Unique constraints: `(tenant_id, idempotency_key)` and `(job_id, row_number)`.
- Transactional outbox for reliable completion events.

## 2. How do you notify users about dirty data or completion?
- Persist row-level validation errors with row number, column, error code and reason.
- Examples: row 105 INVALID_AMOUNT; row 209 MISSING_FIELD; row 510 INVALID_DATE.
- Generate a downloadable error CSV; show error count and job status in UI.
- Use SSE for live progress and completion; polling as fallback. Email or webhook for offline notifications.
- Use a transactional outbox to persist status and notification events atomically; retry and deduplicate notification delivery.

## 3. How do you handle encryption?
- In transit: TLS 1.2/1.3 for uploads and internal service connections.
- At rest: AES-256 for object storage, database, backups, temporary files and error reports.
- Envelope encryption: generate a DEK per file, encrypt data with AES-256-GCM, wrap the DEK using a KMS-managed KEK. Store encrypted data and wrapped DEK together. Prefer managed storage encryption where appropriate.
- Authorized workers use managed identities and least-privilege KMS permissions.
- Tenant-specific keys if required, key rotation, audit logs and no sensitive data in logs.

## 4. How do you handle authentication and unauthorized access?
- OpenID Connect for authentication, OAuth 2.0 access tokens for API authorization.
- Validate JWT signature, issuer, audience and expiration; support MFA through identity provider.
- RBAC: firm admin, accountant and read-only auditor.
- Derive tenant identity from verified credentials and check resource ownership on every request.
- Database row-level security and tenant-scoped queries; never trust client-supplied tenant IDs alone.
- Private object storage, short-lived resource-specific presigned URLs, managed identities and audit trails.
- Return 401 for unauthenticated requests; 403 or 404 for unauthorized resources.

## 5. How do you handle errors?
| Failure | Approach |
|---|---|
| Interrupted upload | Resumable multipart upload |
| Invalid file format | Reject with descriptive error |
| Invalid rows | Row-level error report |
| Temporary DB/network failure | Exponential backoff with jitter |
| Worker crash | Lease expiry and transactional checkpoint recovery |
| Duplicate messages | Idempotent consumer |
| Retry exhaustion | Dead-letter queue and alert |
| Debit/credit mismatch | Reject publication |

Monitor queue depth, processing latency, retry counts, stuck jobs and error rates. Use correlation IDs for tracing. Do not retry permanent validation errors automatically.

## 6. Idempotency, retries and preventing reprocessing

### Upload-level idempotency
Client supplies an idempotency key. Enforce `UNIQUE(tenant_id, idempotency_key)` and return the existing job for a matching retry. Reject reuse with a different request payload. SHA-256 can detect identical files if business rules prohibit duplicates; identical content may otherwise be a legitimate new upload.

### Atomic job claim
```sql
UPDATE upload_jobs
SET status = 'PROCESSING', worker_id = :worker_id
WHERE job_id = :job_id AND status = 'PENDING';
```
Only the worker affecting one row wins. For recovery, extend the claim logic to eligible retry jobs or expired leases, atomically incrementing the fencing token. Renew leases via heartbeats. Completed jobs are acknowledged without processing again.

### Transactional checkpointing
If a worker crashes after 300,000 of 500,000 rows, resume from the last committed checkpoint rather than inserting those rows again.

```sql
BEGIN;
-- Lock job row and verify current fencing token and expected checkpoint.
-- Bulk insert the next batch and persist row errors.
UPDATE upload_jobs
SET checkpoint = :last_row
WHERE job_id = :job_id AND fencing_token = :token;
-- Roll back if ownership check fails or update affects zero rows.
COMMIT;
```
Enforce `UNIQUE(job_id, row_number)` as a second line of defense. Checkpoints and batch writes must commit together. For XLSX, earlier rows may need to be parsed again to reach the checkpoint; they must not be committed again. For CSV, use safe record-boundary offsets if supported. Pin the immutable object version to prevent input changes during retries.

### Retry policy
- Retry transient failures with exponential backoff and jitter (example base delays: 2, 4, 8, 16, 32 seconds).
- Persist retry count and next retry time; recover expired leases through a reliable scheduler or queue redelivery.
- After retry exhaustion, mark failed and route to DLQ.
- Acknowledge queue messages only after durable completion or a durable retry handoff.
- Atomically publish final data, completion status and outbox event.

**Interview takeaway:** At-least-once delivery can cause repeated execution, but transactional checkpoints, fencing and unique constraints provide effectively exactly-once database effects. Uncommitted work may legitimately be repeated.

---

## 7. Behavioural questions — Microsoft (STAR format)

### Q1. Tell me about a challenging assignment.
**Situation:** At Microsoft, I worked on the Windows OOBE Service Driven Experience (SDX) platform. A challenging assignment was migrating legacy RPS v1 authentication to OAuth 2.0 without disrupting production users.

**Task:** Own HLD, LLD, implementation and production rollout while meeting security and compatibility requirements.

**Action:** Evaluated downstream dependencies, designed OBO token exchange, addressed certificate-based authentication and key management, collaborated on threat modeling, developed a reusable C# OAuth library, added telemetry and executed a phased rollout (5% → 50% → 90% → 100%).

**Result:** Zero observed rollout regressions; reusable library adopted by five partner teams.

**Learning:** Technical correctness alone is insufficient; stakeholder alignment, observability, risk mitigation and operational ownership are equally important.

### Q2. Did you run into any technical disagreements?
**Situation:** During the OAuth migration, a potential disagreement was whether to implement authentication separately in each service or build a reusable library.

**Task:** Ensure a secure, maintainable authentication architecture.

**Action:** Listen to integration and delivery concerns, compare code duplication and inconsistent security against shared-library dependency costs, and propose phased adoption. Build consensus through design reviews.

**Result:** The reusable C# library was adopted by five partner teams; migration completed without observed rollout regressions.

**Learning:** Resolve disagreements through evidence, trade-offs and collaboration, not authority.

### Q3. Tell me about a time when priorities changed.
**Situation:** A proposed example is a Sev-1 identity/authentication incident requiring attention during planned OAuth migration work.

**Task:** Balance production stability with planned feature delivery.

**Action:** Reassess priorities based on customer impact, temporarily deprioritize planned work, collaborate with dependent teams using logs and telemetry, communicate schedule impact, contribute to the Post-Incident Review (PIR), and resume planned work after stabilization.

**Result:** Contributed to incident investigation and PIR; OAuth migration ultimately completed with zero observed rollout regressions.

**Learning:** Prioritize business and customer impact, communicate transparently and retain ownership of long-term commitments.

### Q4. Tell me about a time when you received challenging feedback.
**Situation:** A proposed example is design-review feedback that the OAuth design needed stronger failure handling and downstream dependency analysis.

**Task:** Understand the concerns and improve the architecture rather than defend the initial design.

**Action:** Clarify reviewer expectations, revisit HLD/LLD, improve failure handling, security, backward compatibility, monitoring and rollback strategies, and align stakeholders on the revised design.

**Result:** Migration successfully rolled out to 100% of production traffic with zero observed regressions.

**Learning:** Constructive feedback improves engineering decisions. Seniority does not eliminate the need to listen and learn.

> Verification note: The OAuth migration, phased rollout, library adoption and PIR are based on previously discussed work. The specific disagreement, timing of the Sev-1 interruption and exact design-review feedback are suggested interview narratives, not confirmed historical events. Verify or replace those details with actual experiences before using them in an interview.
