# GSTR1 API Overview

Routes: [gstr1/route.go](gstr1/route.go) · Handlers: [gstr1/controller/](gstr1/controller/) · Business logic: [gstr1/service/service.go](gstr1/service/service.go)

- **Server base:** `http://<host>:1508` (port hardcoded in [main.go](main.go))
- **Common prefix:** `/api/v1`

---

## Common Conventions

### Headers
Every `/api/v1/...` request passes through `CheckAndSyncSubscriptionMiddleware()` ([middleware/sync.go](gstr1/middleware/sync.go)).

| Header | Required | Notes |
|---|---|---|
| `Content-Type: application/json` | for POST/PATCH bodies | All JSON-body endpoints |
| `X-Subscription-ID` | optional | If present, middleware loads/creates an `AppSubscriptionSnapshot` for it. If the DB lookup or snapshot creation fails, the request is **aborted** before reaching the handler. |
| `X-Jarvis-App-Name` | optional | Used as `JarvisAppName` when a new snapshot is created. Only read when `X-Subscription-ID` is set. |

> If `X-Subscription-ID` is omitted, the middleware is a no-op and passes through.

### Response envelope
All handlers respond via `ally.GinResponse(c, data, err)` → `ally.Resp` ([plib/ally/model.go:10](plib/ally/model.go#L10)). Every response (success or error) has this shape:

```json
{
  "data": { /* present on success; omitted when null */ },
  "message": "string | object (present on success when handler sets a message)",
  "error": { /* present on failure */ },
  "status": true
}
```
- `status` = `true` on success, `false` on error.
- On error, `data`/`message` are omitted and `error` is populated. HTTP status code is derived from the `perror` type (see table below). `debug_msg`/`trace` are stripped unless `error.debug_msg` config is true.

### Error type → HTTP code
| `perror` constructor | HTTP | Typical trigger |
|---|---|---|
| `InvalidParamError` | 422 | JSON/query binding failure (missing/ill-typed fields) |
| `VError` | 422 | Required field empty |
| `CustomError` | 400 | Business-rule failure (e.g. pre-flight, guard) |
| `NotFoundError` | 404 | Record not found |
| `SelectError` | 500 | DB read failure |
| `InsertError` | 500 | DB write failure |
| `ConnError` | 500 | DB connection failure |

### Middleware-level error cases (apply to ALL endpoints below)
These happen before the handler runs, when `X-Subscription-ID` is set:
- DB connection failure → `500` `ConnError` (`database connection failed`).
- Snapshot lookup non-not-found DB error → `500` `SelectError`.
- Snapshot creation failure (when not found) → `500` `InsertError` (`failed to create snapshot`).

---

## 1. Ingest Workspace

| | |
|---|---|
| **URL** | `POST http://<host>:1508/api/v1/gstr1/ingest` |
| **Handler** | `IngestWorkspace` → `IngestRequest.ProcessReq` ([service.go:26](gstr1/service/service.go#L26)) |

**Headers:** `Content-Type: application/json` (+ common headers above)

**Request body**
```json
{
  "subscription_id": "SUBS_123",
  "companies": [
    {
      "gstin": "08ADHFS2683M1ZF",
      "user_id": "portal_user",
      "password": "portal_pass",
      "filing_period": "032026",
      "company_name": "ACME PVT LTD",
      "vch_file_url": "https://.../vouchers.json"
    }
  ],
  "subs_validation_meta": { /* lib.SubsValidationMeta — GSP/app metadata */ }
}
```

**Response body (success — `200`)**
```json
{
  "status": true,
  "data": {
    "batch_id": 45,
    "filing_jobs": [
      { "gstin": "08ADHFS2683M1ZF", "filing_id": 123, "err": null }
    ]
  }
}
```
> Per-company entries report a non-zero `filing_id` on success; a company that failed to insert carries an `err` and `filing_id = 0`, while other companies in the same batch still succeed (partial success within a `200`).

**All cases**
| Case | HTTP | Body |
|---|---|---|
| Success | 200 | `batch_id` + `filing_jobs[]` as above |
| Malformed JSON body | 422 | `InvalidParamError` |
| `subscription_id` empty | 422 | `VError` "subscription_id is required" |
| `companies` empty/missing | 422 | `VError` "companies is required" |
| Pre-flight validation fails (download/structural check per GSTIN) | 400 | `CustomError` with `error.info.errors[]` = `[{ gstin, errs:[{field,message}] }]` |
| Subscription not found / DB write of batch fails | 500 | `SelectError` / `InsertError` |

---

## 2. Invoice Error Listing

| | |
|---|---|
| **URL** | `GET http://<host>:1508/api/v1/gstr1/invoice-error/listing` |
| **Handler** | `GetInvoiceErrorListing` → `GetInvoiceErrorListingReq.ProcessReq` ([service.go:72](gstr1/service/service.go#L72)) |

**Headers:** common headers only (no body)

**Query params**
| Param | Type | Required | Notes |
|---|---|---|---|
| `filing_detail_id` | int | yes | Filing whose errors to list |
| `is_resolved` | bool | no | Filter value |
| `is_resolved_set` | bool | no | Must be `true` to actually apply `is_resolved` (distinguishes "not passed" from "false") |

**Example:** `/api/v1/gstr1/invoice-error/listing?filing_detail_id=123&is_resolved=false&is_resolved_set=true`

**Response body (success — `200`)** — enveloped with filing metadata, errors grouped by invoice workspace (`mapper.ErrorListingResp`):
```json
{
  "status": true,
  "message": "success",
  "data": {
    "batch_id": 45,
    "filing_detail_id": 123,
    "gstin": "08ADHFS2683M1ZF",
    "filing_period": "032026",
    "company_name": "ACME PVT LTD",
    "invoices": [
      {
        "vch_pk": 9001,
        "vch_no": "INV-001",
        "vch_date": "2026-03-12",
        "party_name": "XYZ Traders",
        "source_invoice_id": "SRC-7781",
        "source_table_name": "tran1",
        "source_db_name": "busy_acme_2526",
        "errs": [
          {
            "err_id": 555,
            "error_code": "ERR_GSTIN_INVALID",
            "err_msg": "Party GSTIN is invalid",
            "fields": [
              {
                "display_name": "Party GSTIN",
                "field_path": "party.gstin",
                "current_value": "08ABC..."
              }
            ]
          }
        ]
      }
    ]
  }
}
```
> **Changed (commit `7142f9b`):** previously `data` was a bare array of workspaces. It is now an object envelope carrying `batch_id`/`filing_detail_id`/`gstin`/`filing_period`/`company_name` with the array under `invoices`. Each invoice also gained `vch_date`, `source_invoice_id`, `source_table_name`, `source_db_name` (the `source_*` fields drive the after-fix endpoint, #9).

**All cases**
| Case | HTTP | Body |
|---|---|---|
| Success | 200 | envelope above; empty `invoices: []` when no errors |
| Query binding failure | 422 | `InvalidParamError` |
| `filing_detail_id` missing/0 | 400 | `CustomError` "filing detail id is required" |
| Filing detail / subscription / gstin lookup fails | 500 | `SelectError` |
| DB read failure | 500 | `SelectError` |

---

## 3. Filing Batch Details

| | |
|---|---|
| **URL** | `GET http://<host>:1508/api/v1/filing-batch/details/` |
| **Handler** | `GetFilingBatchDetails` → `GetFilingBatchDetailsReq.ProcessReq` ([service.go:225](gstr1/service/service.go#L225)) |

> Lives under the `filing-batch` group, **not** `gstr1` ([route.go:54-57](gstr1/route.go#L54-L57)). Note the trailing slash.

**Headers:** common headers only (no body)

**Query params**
| Param | Type | Required |
|---|---|---|
| `filing_batch_id` | int | yes |

**Example:** `/api/v1/filing-batch/details/?filing_batch_id=45`

**Response body (success — `200`)**
```json
{
  "status": true,
  "message": "success",
  "data": [
    { "company_name": "ACME PVT LTD", "filing_detail": 123 },
    { "company_name": "XYZ TRADERS",  "filing_detail": 124 }
  ]
}
```

**All cases**
| Case | HTTP | Body |
|---|---|---|
| Success | 200 | array of `{ company_name, filing_detail }`; empty `data: []` if batch has no jobs |
| Query binding failure | 422 | `InvalidParamError` |
| `filing_batch_id` missing/0 | 400 | `CustomError` "filing batch id is required" |
| DB read failure | 500 | `SelectError` |

---

## 4. Batch Status Stream (SSE)

| | |
|---|---|
| **URL** | `GET http://<host>:1508/api/v1/gstr1/batch/:batch_id/stream` |
| **Handler** | `BatchStream` ([batchStream.go:26](gstr1/controller/batchStream.go#L26)) |

This is a **Server-Sent Events** stream, not a normal JSON endpoint.

**Path param:** `batch_id` (int).

**Response headers (set by handler)**
```
Content-Type: text/event-stream
Cache-Control: no-cache
Connection: keep-alive
X-Accel-Buffering: no
```

**Event stream**
Each event is `event: <name>` + `data: <json>`. The `data` payload (for `snapshot`/`update`) is:
```json
{
  "batch_id": 45,
  "total_jobs": 2,
  "completed": 1,
  "failed": 0,
  "batch_status": "in_progress",
  "filing_jobs": [
    {
      "filing_id": 123,
      "company_name": "ACME PVT LTD",
      "gstin": "08ADHFS2683M1ZF",
      "stage": "session_verified",
      "stage_status": "awaiting_user",
      "job_status": "in_progress",
      "total_vchs": 100,
      "valid_vchs": 100,
      "invalid_vchs": 0,
      "action": {
        "message": "OTP required to verify your GST portal session...",
        "api_url": "/api/v1/gstr1/resume/session-via-otp",
        "meta_info": {}
      }
    }
  ]
}
```
**When `action` is present** ([events/payload.go](gstr1/events/payload.go)):
1. `stage_status = awaiting_user` **and** the `(stage, halt_reason)` pair exists in `haltActionMap` — e.g. OTP card pointing to `/api/v1/gstr1/resume/session-via-otp`.
2. **Added (commit `7142f9b`):** `stage = validation` **and** `invalid_vchs > 0` (validation error-wait) — action points to `/api/v1/gstr1/resume/after-fix` with:
   ```json
   "action": {
     "message": "3 invoice(s) have validation errors. Fix them to continue.",
     "api_url": "/api/v1/gstr1/resume/after-fix",
     "meta_info": { "errored_source_invoice_ids": ["SRC-7781", "SRC-7782"] }
   }
   ```
Otherwise `action` is omitted.

**Event sequence / cases**
| Event | When | `data` |
|---|---|---|
| `snapshot` | immediately on connect (and on browser reconnect) | full payload above |
| `update` | on every pipeline stage transition | full payload (browser replaces entire state) |
| `close` | batch reaches a terminal state | `{}` — browser should stop retrying |
| `error` | payload build fails after headers already sent | `{ "message": "failed to load batch" }` (stream then ends) |
| Invalid `batch_id` (non-numeric) | before stream opens | normal JSON `422` `VError` "invalid batch_id: must be a number" |
| DB (read) connection failure | before stream opens | normal JSON `500` error |
| Browser disconnect | context cancelled | stream exits cleanly, no event |

---

## 5. Batch Status (REST fallback)

| | |
|---|---|
| **URL** | `GET http://<host>:1508/api/v1/gstr1/batch/:batch_id/status` |
| **Handler** | `BatchStatus` ([batchStream.go:94](gstr1/controller/batchStream.go#L94)) |

One-shot JSON snapshot — same payload as the SSE `snapshot` event (including the validation error-wait `action` card described in #4). Used as a fallback when the SSE connection drops.

**Path param:** `batch_id` (int).

**Response body (success — `200`)**
```json
{
  "status": true,
  "data": {
    "batch_id": 45,
    "total_jobs": 2,
    "completed": 1,
    "failed": 0,
    "batch_status": "in_progress",
    "filing_jobs": [ /* FilingJobEvent[] — same shape as SSE */ ]
  }
}
```

**All cases**
| Case | HTTP | Body |
|---|---|---|
| Success | 200 | full batch payload |
| Invalid `batch_id` (non-numeric) | 422 | `VError` "invalid batch_id: must be a number" |
| DB read connection failure | 500 | error |
| Batch not found | 500 | `BuildBatchPayload` returns a wrapped load error |

---

## 6. Start Batch Processing

| | |
|---|---|
| **URL** | `POST http://<host>:1508/api/v1/gstr1/batch/start-processing` |
| **Handler** | `StartBatchProcessing` ([controller.go:217](gstr1/controller/controller.go#L217)) |

Pushes **eligible** filing jobs of a batch into the pipeline asynchronously (background goroutines) and returns counts immediately.

**Eligibility (ALL must be true):** `agent_state = validation` · `agent_state_status = completed` · `scheduler_state = in_progress` · `invalid_vchs = 0`.

**Headers:** `Content-Type: application/json`

**Request body**
```json
{ "batch_id": 45 }
```

**Response body (success — `200`)**
```json
{
  "status": true,
  "data": {
    "message": "batch processing started",
    "batch_id": 45,
    "eligible_count": 2,
    "eligible_ids": [123, 124],
    "skipped_count": 1,
    "skipped_ids": [125]
  }
}
```

**All cases**
| Case | HTTP | Body |
|---|---|---|
| Success (jobs fired) | 200 | counts as above |
| Success (no eligible jobs) | 200 | `eligible_count: 0`, `eligible_ids: []` — nothing fired |
| `batch_id` missing/0 / bad JSON | 422 | `VError` "batch_id is required" |
| DB write connection failure | 500 | error |
| Eligible/skipped query failure | 500 | `SelectError` |

> Pipeline outcomes (success/halt/fail per job) are **not** in this response — observe them via the SSE stream (#4) or status fallback (#5).

---

## 7. Resume — Session via OTP

| | |
|---|---|
| **URL** | `POST http://<host>:1508/api/v1/gstr1/resume/session-via-otp` |
| **Handler** | `ResumeSessionViaOtp` → `ResumeSessionViaOtpReq.ProcessReq` ([service.go:148](gstr1/service/service.go#L148)) |

Resumes a pipeline halted at **session_verified** with `halt_reason = otp_required`. Returns immediately; pipeline resumes asynchronously.

**Headers:** `Content-Type: application/json`

**Request body** — both fields required (`binding:"required"`):
```json
{ "filing_detail_id": 123, "otp": "456789" }
```

**Response body (success)**
```json
{
  "status": true,
  "message": "OTP accepted. Resuming filing in the background."
}
```

**All cases**
| Case | HTTP | Body |
|---|---|---|
| Success — OTP accepted, pipeline resumed async | 200 | message "OTP accepted..." |
| Missing `filing_detail_id` / `otp` / bad JSON | 422 | `InvalidParamError` |
| DB write connection failure | 500 | error |
| `ResumeGuard` fails (job not awaiting_user, or halt_reason mismatch) | 400/500 | guard error (job not in resumable state) |
| OTP verification fails at GWS | 400 | `CustomError` "Pinnacle OTP verification failed: ..." — job is also marked `failed` in DB |
| DB state update fails after OTP success | 500 | `InsertError`/update error |

---

## 8. Resume — Verify Filing via OTP

| | |
|---|---|
| **URL** | `POST http://<host>:1508/api/v1/gstr1/resume/verify-filing` |
| **Handler** | `ResumeVerifyFilingViaOtp` → `ResumeVerifyFilingViaOtpReq.ProcessReq` ([service.go:190](gstr1/service/service.go#L190)) |

Resumes a pipeline halted at the **verify_filing / auth_verified** stage with `halt_reason = otp_required`. The OTP is stashed into `Meta` for the filing stage, the stage is marked completed, and the pipeline resumes asynchronously.

**Headers:** `Content-Type: application/json`

**Request body** — both fields required (`binding:"required"`):
```json
{ "filing_detail_id": 123, "otp": "456789" }
```

**Response body (success)**
```json
{
  "status": true,
  "message": "OTP accepted. Resuming filing in the background."
}
```

**All cases**
| Case | HTTP | Body |
|---|---|---|
| Success — OTP stored, pipeline resumed async | 200 | message "OTP accepted..." |
| Missing `filing_detail_id` / `otp` / bad JSON | 422 | `InvalidParamError` |
| DB write connection failure | 500 | error |
| `ResumeGuard` fails (job not awaiting_user, or halt_reason mismatch) | 400/500 | guard error |
| DB state update (auth_verified completed) fails | 500 | update error |

> Unlike #7, the GWS OTP call here happens **inside the filing stage** during async resume — so a wrong OTP surfaces via the SSE stream as a job failure, not in this synchronous response.

---

## 9. Resume — After Fix  *(new — commit `7142f9b`)*

| | |
|---|---|
| **URL** | `POST http://<host>:1508/api/v1/gstr1/resume/after-fix` |
| **Handler** | `ResumeAfterFix` → `ResumeAfterFixReq.ProcessReq` ([service.go:580](gstr1/service/service.go#L580)) |

Resumes a filing job that is parked in the **validation error-wait** state (`agent_state = validation`, `invalid_vchs > 0`). The client fixes invoices in the **source/warehouse DB**, then calls this endpoint with the source invoice IDs. The handler re-fetches those invoices fresh from the warehouse, overwrites the workspace `vch_data`, re-runs validation, resolves/creates errors, recomputes valid/invalid counts, and — **only if zero invalid invoices remain** — auto-resumes the pipeline asynchronously. Unlike the OTP resumes, this is a synchronous request that returns the post-revalidation state (not a 202 fire-and-forget).

> This is **not** the same as `PATCH /api/v1/gstr1/error/:id/fix` (Appendix), which applies in-place field corrections passed in the request. After-fix pulls corrected data from the source DB by `source_invoice_id`.

**Headers:** `Content-Type: application/json`

**Request body**
```json
{
  "batch_id": 45,
  "filing_detail_id": 123,
  "source_db_name": "busy_acme_2526",
  "fixed_invoices": [
    { "source_invoice_id": "SRC-7781" },
    { "source_invoice_id": "SRC-7782" }
  ]
}
```
| Field | Type | Required | Notes |
|---|---|---|---|
| `filing_detail_id` | int | yes (`binding:"required"`) | Filing job to resume |
| `fixed_invoices` | array | yes (`binding:"required"`) | Each item needs `source_invoice_id` |
| `fixed_invoices[].source_invoice_id` | string | yes (`binding:"required"`) | Source-side invoice id, matched against workspace rows |
| `source_db_name` | string | effectively required | Warehouse DB to re-fetch from; if empty, every ref lands in `not_synced_invoices` |
| `batch_id` | int | no | Used for SSE emit context |

**Response body (success — `200`)** (`mapper.ResumeAfterFixResp`)
```json
{
  "status": true,
  "message": "success",
  "data": {
    "filing_detail_id": 123,
    "invalid_vchs": 0,
    "resumed": true,
    "remaining_errored_invoices": [],
    "not_synced_invoices": []
  }
}
```
- `resumed = true` only when `invalid_vchs == 0` after re-validation (pipeline fired async).
- When errors remain, `resumed = false`, `invalid_vchs > 0`, and `remaining_errored_invoices[]` holds the still-failing workspaces (same shape as #2's `invoices[]`).
- `not_synced_invoices[]` lists refs that couldn't be re-synced (no matching workspace, empty `source_db_name`, missing from warehouse fetch, or warehouse fetch error).

**All cases**
| Case | HTTP | Body / Notes |
|---|---|---|
| Success — all fixed, pipeline resumed | 200 | `resumed: true`, `invalid_vchs: 0`, empty remaining |
| Success — some still invalid | 200 | `resumed: false`, `remaining_errored_invoices[]` populated; pipeline **not** resumed |
| Success — some refs not syncable | 200 | `not_synced_invoices[]` populated (others may still process) |
| Bad JSON / missing `filing_detail_id` / missing `fixed_invoices` (or their `source_invoice_id`) | 422 | `InvalidParamError` |
| No valid `source_invoice_id` values provided | 422 | `VError` "no fixed invoices provided" |
| Job in terminal scheduler state (success/failed/cancelled) | 400 | `CustomError` "filing_detail_id=… is in terminal state …; resume not applicable" |
| Job not in error-wait state (not `validation`, or `invalid_vchs <= 0`) | 400 | `CustomError` "filing_detail_id=… is not in error-wait state …; resume not applicable" |
| DB write connection / load / workspace query failure | 500 | DB error |
| Transaction failure during re-validation/update | 500 | rolled back (`HandleTxnCommitRollback`) |

---

## Appendix — Other registered GSTR1 routes

| Method | URL | Handler | Purpose |
|---|---|---|---|
| `POST` | `/api/v1/gstr1/upload` | `UploadFile` | Multipart `file` → S3, returns 1-hour presigned URL `{ object_key, presigned_url, expires_in_sec }` |
| `POST` | `/api/v1/gstr1/start-pipeline` | `StartPipeline` | Body `{ filing_detail_id }`; triggers full pipeline. Response `{ message, filing_detail_id }` |
| `PATCH` | `/api/v1/gstr1/error/:id/fix` | `FixInvoiceError` | Body `{ corrections: { "field.path": value } }`; applies + re-validates. Response `{ resolved_count, new_error_count, remaining_errors[] }` |
| `POST` | `/api/v1/gstr1/test/generate-json` | `TestGenerateJson` | Test-only: run generateJson stage |
| `POST` | `/api/v1/gstr1/test/reconcile-json` | `TestReconcileJson` | Test-only: run reconcileJson stage |
| `POST` | `/api/v1/gstr1/test/generate-summary` | `TestGenerateSummary` | Test-only: run summary stage |
| `POST` | `/api/v1/gstr1/test/verify-filing` | `TestGenerateSummary` | Test-only (currently wired to summary handler) |
| `POST` | `/api/v1/gstr1/test/pinnacle-session-otp` | `TestPinnacleSessionOtp` | Test-only: Pinnacle `/authenticateotp` |
| `POST` | `/api/v1/gstr1/test/pinnacle-session-auth-token` | `TestPinnacleSessionAuthToken` | Test-only: Pinnacle `/authenticateauthtoken`, body `{ otp }` |
| `POST` | `/api/v1/gstr1/test/file-gstr1` | `TestFileGstr1` | Test-only: run filing stage (does NOT hit live portal) |
