# Supabase and Next.js checks

Last reviewed: 2026-12-03. Use together with generic.md. Platform requirements change, so confirm against current Supabase docs before marking anything as done.

## Detecting this stack

package.json with @supabase/supabase-js or @supabase/ssr, a supabase/ folder (migrations, functions, config.toml), generated database types, next in dependencies, app/ or pages/ directories, middleware.ts.

## Supabase platform setup

Record each item in docs/hipaa/safeguards.md as Done, Missing or Unknown. These are settings the code cannot show, so ask the user.

- **BAA and HIPAA add-on**: Supabase requires a signed BAA and the HIPAA add-on for PHI. At the time of review this needs the Team plan or above; Free and Pro have no BAA. No BAA means PHI should not be in the project (Blocker).
- **High Compliance project**: each project holding PHI is marked High Compliance in project settings. This is per project.
- **Required project settings** (per Supabase's shared responsibility model at time of review): Point in Time Recovery, SSL enforcement, network restrictions, MFA enforced for the organization, Postgres connection logging kept on. Fix whatever the Security Advisor flags.
- **No PHI in public Storage buckets** (Blocker).
- **Self-hosted Supabase** is outside Supabase's HIPAA program; compliance then depends entirely on the hosting setup.
- **Environments**: preview branches, staging and local databases should use synthetic data unless they are also covered and configured.

## Row Level Security

- **Policies not in the repo**: if there is no supabase/migrations folder (or it lacks policies), the database rules can't be reviewed from code. Mark RLS as Unknown and suggest running `supabase db pull` with the Supabase CLI, which writes the current remote schema, including RLS policies, into a migration file. Reviewing that file (and keeping future changes as migrations) makes RLS checkable. Suggest it; do not run it without asking, since it needs database credentials.
- **RLS on every table in exposed schemas** (Blocker if a PHI table has RLS off): anything in the public schema (or other schemas exposed through the API) is reachable with the anon key, which is public by design.
- **Policies match the access matrix**: check SELECT, INSERT, UPDATE and DELETE separately. A common gap is a correct SELECT policy with a permissive UPDATE or DELETE.
- **Scope from auth.uid()**: policies derive scope from the authenticated user and assignment tables, not from columns the client can write.
- **Column-level limits**: RLS filters rows, not columns. If a role may see a row but not its identifiers (for example admins without names), use a restricted view, a separate table, column privileges, or server code that selects specific columns.
- **Views bypass RLS by default** (Warning or Blocker): a view runs with its owner's rights unless created with security_invoker = true (Postgres 15+). Check every view over PHI tables.
- **SECURITY DEFINER functions** (Warning or Blocker): they run as their owner and skip RLS. They must check the caller (auth.uid() and role) themselves, set a fixed search_path, and not be executable by anon unless intended.
- **Helper functions in policies**: functions like is_assigned_patient should be stable, fast, and themselves safe to call.

## Service role key

- **Never in client code** (Blocker): the service role key bypasses RLS. It must not appear in any NEXT_PUBLIC_ variable, client component, mobile app or browser bundle.
- **Server use re-applies scope** (Blocker if a request-driven path skips it): when a server action, route handler or job uses the service role client on behalf of a user, it must filter rows to that user's scope and select only allowed columns. A frequent pattern: an export or report built with the admin client that returns every patient with full identifiers, regardless of who asked.
- **Prefer the user's client**: use the request-scoped client (with the user's session) wherever possible so RLS does the work.

## Storage

- PHI buckets private, with RLS policies on storage.objects that mirror the access matrix.
- Signed URL expiry short (a few minutes for downloads). Long expiry such as an hour or more is a Warning for PHI files.
- File paths should not contain names or other identifiers.

## Realtime, Edge Functions and database features

- **Realtime**: confirm subscriptions to PHI tables respect RLS and that broadcast or presence channels do not carry PHI to unauthorized users.
- **Edge Functions**: confirm with the user whether their BAA and configuration cover Edge Functions and their logs. Do not log payloads. Some teams move PHI processing to other BAA-covered infrastructure; record the decision.
- **Outbound calls from Postgres** (pg_net, http extension, database webhooks): each destination is a vendor that may receive PHI. Add it to vendors.md and check its BAA and authentication.
- **Audit**: triggers writing to an audit table work well; make the audit table insert-only for app roles and keep it out of the client's reach.

## Auth

- **Custom SMTP**: default Supabase email is not meant for production. A custom SMTP provider that may send PHI needs a BAA; better to keep auth emails free of PHI.
- **MFA**: available in Supabase Auth; recommend for clinician and admin accounts.
- **Session settings**: check JWT expiry, refresh token rotation and inactivity timeouts.
- **Allowed redirect URLs**: restrict to known domains so magic links and resets cannot be redirected.

## Next.js

- **Server actions and route handlers are public endpoints** (Blocker if unchecked): each one must authenticate the caller and authorize the specific record, even if the UI only shows it to certain roles.
- **Middleware is not the security boundary**: use it for redirects, but enforce access again in each server action, route handler and data query. Keep Next.js patched; CVE-2025-29927 allowed middleware to be bypassed with a crafted header on unpatched versions (fixed in 12.3.5, 13.5.9, 14.2.25 and 15.2.3).
- **Data sent to client components**: props passed from server to client components are serialized into the page. Passing a full patient record sends every field to the browser. Map to the fields the UI needs.
- **NEXT_PUBLIC_ variables** are bundled into client code. Only public values belong there.
- **Caching** (Warning): pages and fetches that return PHI must be dynamic and uncached. Check fetch cache options, route segment config, unstable_cache or "use cache" usage, and CDN caching headers.
- **Server logs**: console.log in server code goes to the host's logs (Vercel, Amplify/CloudWatch, others). That host needs a BAA covering logs, or the logs must stay PHI-free.
- **Fire-and-forget work** (Warning): setTimeout or unawaited promises after a server action returns may never run on serverless hosts. Use a queue, a scheduled job, or a database-driven worker for exports and processing.
- **Hosting BAA**: confirm the host (Vercel, AWS Amplify, Netlify, self-managed) offers a BAA covering functions, logs and edge caching for this plan, and record it in vendors.md.
- **Source maps and error pages**: do not ship source maps publicly if they reveal internals; custom error pages should not echo data.

## Sources

- Supabase, HIPAA compliance: https://supabase.com/docs/guides/security/hipaa-compliance
- Supabase, HIPAA projects: https://supabase.com/docs/guides/platform/hipaa-projects
- Supabase, Shared responsibility model: https://supabase.com/docs/guides/deployment/shared-responsibility-model
- Supabase, Row Level Security: https://supabase.com/docs/guides/database/postgres/row-level-security
- Next.js, Data security guide: https://nextjs.org/docs/app/guides/data-security
- Next.js advisory for CVE-2025-29927: https://github.com/vercel/next.js/security/advisories/GHSA-f82v-jwr5-mffw
