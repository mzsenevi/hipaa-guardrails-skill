# Generic checks (any stack)

Last reviewed: 2026-12-03. Use these for every project, then add the matching stack file. Each check says what to look for and the usual fix. Severities are defaults; adjust if the context clearly makes something better or worse.

## Authorization

- **Server-side enforcement** (Blocker if missing): every endpoint, server function, RPC and background job that reads or writes PHI checks who the caller is and whether they may access that record. Hiding a button or route in the UI is not access control.
- **Scope comes from the session** (Blocker if missing): the patient, clinic or tenant a user can reach is derived from their authenticated identity and assignments, never from an ID or role sent in the request body, query string or header.
- **Deny by default** (Warning; Blocker once an unhandled role can log in): access checks should list the roles that are allowed and refuse everything else. Code like "if clinician, filter; if patient, filter; otherwise return everything" silently gives full access to any role added later (support staff, bots, system accounts). Check every role branch, including the final else. This is especially important when a new role is planned.
- **Privileged clients** (Blocker if reachable from the client, Warning otherwise): admin SDKs, service keys and "bypass" database roles skip normal access rules. When server code uses them, it must re-apply the requester's scope and column limits itself.
- **Role changes and offboarding** (Warning): removing a role or deactivating a user actually ends access: sessions, refresh tokens, API keys and chat or file access.

## Minimum necessary

- **Column selection** (Warning; Blocker if it exposes identifiers to a role the access matrix denies): queries select only the fields the role needs. Avoid select-all on PHI tables, and avoid passing full records to the client.
- **Role-specific views**: admins, support and analytics usually need IDs, counts or de-identified data, not names and contact details.

## Exports, reports and downloads

- **Scope** (Blocker if wrong): rows filtered to the requester's scope, columns filtered by role.
- **Purpose and audit** (Warning if missing): record who exported what, why, when and from where, and record each download, not just the request.
- **Delivery** (Warning): files stored privately; download links short-lived (minutes, not hours or days); no PHI files emailed as attachments.
- **CSV formula injection** (Warning): cells starting with =, +, -, @, tab or carriage return can run as formulas in spreadsheet apps. Prefix such values with a single quote or otherwise neutralize them.
- **Size and background work**: long exports run in a job system the platform keeps alive, not in fire-and-forget code after the response returns.

## Logging and errors

- **No PHI in logs** (Warning; Blocker if the log destination has no BAA): do not log request bodies, query results, full user objects or error objects that contain records. Log IDs, not names or values.
- **Error messages to users**: generic messages to the client; details only in protected server logs.
- **Retention and access**: log retention is set and recorded; only the right people can read logs.

## Third parties

- **BAA for every vendor PHI reaches** (Blocker if PHI reaches a vendor with no BAA): hosting, database, file storage, email, SMS, push, error tracking, logging, analytics, customer support tools, AI/LLM APIs, couriers.
- **Error tracking and session replay** (Warning or Blocker): tools like error trackers capture request data, breadcrumbs and screenshots. Use a BAA-covered plan with scrubbing, or turn capture off on PHI pages. Session replay on PHI screens is a Blocker without a BAA.
- **Analytics and tracking pixels** (Blocker on authenticated PHI pages without a BAA): do not load third-party trackers on logged-in pages that show PHI. See HHS online tracking guidance.
- **AI and LLM calls** (Blocker without a BAA): sending PHI in prompts, embeddings or file uploads to an AI provider needs a BAA that covers that specific service and configuration. Otherwise de-identify first.

## Notifications and messages

- **Email, SMS and push content** (Warning): keep bodies minimal ("You have a new message, open the app"). Push notifications show on lock screens. Avoid diagnoses, results and names in subjects and previews.
- **Auth emails**: password reset and invite emails go through a provider with a BAA if they can contain PHI. Prefer keeping them PHI-free.

## URLs, caching and the browser

- **No PHI in URLs** (Warning): URLs end up in logs, browser history and referrer headers. Use IDs, not names, emails or dates, and never put health values in query strings.
- **Caching** (Warning): responses with PHI send Cache-Control: no-store or equivalent, and are not cached by CDNs or shared caches.
- **Browser storage** (Warning): avoid storing PHI in localStorage, sessionStorage or IndexedDB. If offline storage is required, encrypt it and clear it on logout.
- **Security headers**: HSTS, frame protection, nosniff, a referrer policy, and ideally a content security policy.

## Files and uploads

- **Private by default** (Blocker if PHI is public): buckets or folders holding PHI are private, with access checks per file.
- **Short-lived links** (Warning): signed or presigned URLs expire quickly.
- **Validation**: check file type and size; consider malware scanning for uploads shared between users.

## Background jobs and scheduled tasks

- Jobs that process PHI run inside BAA-covered infrastructure, authenticate to the services they call, and do not log payloads.
- Retries and dead-letter queues hold PHI too; protect and expire them.
- Serverless functions may stop as soon as the response is sent. Work started after the response (timers, unawaited promises) can silently fail. Use a queue or a job runner.

## Authentication and sessions

- **MFA** (Info under the current rule, strongly recommended): especially for admin and clinician accounts.
- **Session lifetime** (Warning if unlimited): idle timeout and absolute expiry; logout invalidates server-side sessions.
- **Shared accounts** (Blocker): one person, one account.

## Data lifecycle

- **Dev and test data** (Blocker if real PHI is in non-production environments without the same safeguards): use synthetic data. Do not copy production databases to laptops or preview environments.
- **Deletion and retention**: deleting a patient handles related records, files, backups (by policy), search indexes and caches. Document what is kept and why.
- **Backups**: enabled, encrypted, restore tested, and recorded in docs/hipaa/safeguards.md.

## Audit trail

- **Coverage** (Warning if missing): create, update and delete on PHI tables, plus exports, downloads and bulk views.
- **Protection** (Warning): ordinary users and app admins cannot edit or delete audit records.
- **Content**: IDs and metadata; avoid duplicating full PHI values unless needed.

## Secrets and dependencies

- Secrets live in a secrets manager or the platform's encrypted settings, never in the repo or client bundles.
- Keep frameworks patched; security fixes in auth and routing layers matter more than usual in health apps.
