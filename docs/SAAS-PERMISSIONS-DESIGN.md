# SaaS Permissions Architecture — Draft

**Status:** Design only. Not approved for production.
**Repository branch:** `saas/permissions-design`
**Scope:** YOUNES CRM database/auth as the future merchant SaaS foundation.
**Out of scope:** HERMANO FOOD's separate website and Supabase project. No existing CRM data is to be deleted by this design.

## 1. Current audit findings

Read-only inspection of CRM Supabase project `axmtmljpdwmpsclxzldt` found:

- `crm_tenants` currently has no tenant rows.
- `crm_profiles` currently has one profile; its tenant is NULL and its profile role is `admin`.
- The current helper `public.crm_current_tenant_id()` reads `app_metadata.crm_tenant_id`.
- Most tenant-table policies currently grant access when JWT `app_metadata.crm_role = 'admin'`, OR when row `tenant_id` matches `crm_current_tenant_id()`.
- The broad `admin` condition is a platform-wide bypass. It must not be assigned to merchant admins.
- The own-profile UPDATE policy permits a user to update their own profile row, and its check does not protect every sensitive profile field (for example `role` and `is_active`).
- `crm_profiles.role` currently has a CHECK constraint allowing `admin`, `manager`, `commercial`, and `user`.
- All inspected public tables have RLS enabled. Some legacy Barber/HERMANO-related tables still exist in the database; this permissions design does not delete or alter their data.

## 2. Target roles

| Role | Scope | Intended permissions |
|---|---|---|
| Super Admin | Whole platform | Manage merchants/tenants, plans, subscriptions, billing records, platform settings and global reports |
| Merchant Admin | One merchant tenant | Manage only that tenant's loyalty program, customers, cards, rewards, transactions and staff |
| Employee | One merchant tenant | Only the operational permissions explicitly granted to their role |
| Customer | Public/customer-facing flows | Only their own loyalty card, balance, history and eligible redemption actions |

There is one platform Super Admin (the platform owner). Do not create a separate commercial-staff role unless the product requirements change.

## 3. Recommended authorization model

1. Treat Supabase Auth as identity only.
2. Keep platform-level authority in server-managed `auth.users.raw_app_meta_data` / JWT `app_metadata`; never use user-editable `user_metadata` for authorization.
3. Use a dedicated tenant-membership relation (proposed: `crm_tenant_memberships(user_id, tenant_id, role, is_active)`) as the source of truth for merchant membership and employee role. This supports a user belonging to more than one tenant in the future.
4. A membership row must be created, changed, disabled, or removed only by a trusted server-side path. A browser client must never be able to grant itself a role, change tenant ownership, or activate itself.
5. Tenant data policies should require an active membership for the row's `tenant_id`; operation-specific policies should distinguish merchant admin from employee capabilities.
6. The Super Admin bypass must check a dedicated platform claim (for example `platform_role = 'super_admin'`), not the old generic `crm_role = 'admin'` claim. The existing owner account must be preserved and explicitly mapped during a reviewed migration to avoid lockout.
7. `crm_profiles` should contain profile/display information, not be the authority for platform or tenant permissions. Self-service profile updates must be limited to safe profile columns. Sensitive fields such as role, tenant assignment, activation status, and password-change enforcement must be server-managed.
8. Any server-side function that writes membership or platform roles must validate the caller and target tenant, use a fixed safe `search_path`, and have the minimum possible grants. Do not expose a service-role key in the browser.

## 4. Migration strategy (not yet written or applied)

### Phase A — inventory and compatibility
- Enumerate every public table, view, function, trigger, storage bucket and Edge Function that reads/writes CRM data.
- Inspect all client queries and UI assumptions about `crm_profiles.role`, `crm_role`, `crm_tenant_id`, and `crm_current_tenant_id()`.
- Identify the exact tenant-owned tables and any intentional public/anonymous policies.
- Confirm how the existing Super Admin account is provisioned and how the current login screen will recognize the new role model.

### Phase B — additive schema
- Add tenant membership structure and role constraints without dropping existing columns or rows.
- Add narrowly scoped helper logic only after reviewing RLS recursion and function privileges.
- Keep the existing profile and tenant data intact.

### Phase C — staged policy transition
- Add new policies and validate them against test identities for Super Admin, Merchant Admin, Employee, unrelated tenant, and unauthenticated visitor.
- Verify both positive and negative cases, including cross-tenant SELECT/INSERT/UPDATE/DELETE attempts.
- Protect profile fields with column-level grants and/or a trusted update path.
- Do not remove the old policy path until the new path and login flow are verified.

### Phase D — cutover
- Prepare a reversible, separately reviewed migration.
- Preserve the existing owner account and login.
- Apply only after an explicit production approval and an available recovery plan.
- Refresh/reissue sessions after server-managed app metadata changes, because existing JWTs may retain old claims until refreshed.

## 5. Required tests before production

- Super Admin can manage platform-level records and can reach tenant administration.
- Merchant A cannot read or mutate Merchant B data.
- Merchant Admin can manage only their own tenant and its employees.
- Employee cannot grant roles, change tenant IDs, deactivate accounts, or perform admin-only actions.
- A user cannot update their own `role`, `tenant_id`, `is_active`, or other authorization fields.
- Unauthenticated users can access only explicitly intended public signup/claim flows.
- Existing owner can still log in and reach the dashboard after the staged cutover.
- Legacy Barber/HERMANO database objects are not deleted as part of this permissions migration.

## 6. Safety status

- This file is a design note only.
- No SQL migration has been applied or prepared for production.
- No rows, users, tables, policies, functions, or Edge Functions were changed by this design work.
- No backup is claimed to exist. Because the project is currently on the Free plan and the user chose to proceed without a backup, all next work must remain read-only or additive in a separate review branch until the user explicitly approves a production change.


## 7. Phase A — current application and database access audit (read-only)

Reviewed the current `main` branch `index.html` and CRM Supabase catalog/policies on 2026-12-08. No application or database changes were made.

### Front-end findings

- The browser uses the Supabase publishable key and Supabase JS v2.119.2. No service-role key was found in the reviewed login/core page excerpt.
- Login authenticates by email/password, but the UI also maps the literal username `admin` to a hardcoded email and maps other usernames to a synthetic `@younes-crm.internal` address. This is legacy account-routing logic and should be replaced by an explicit invitation/account-creation flow before merchant onboarding.
- After authentication, the client loads `crm_profiles` with `select('*')`, checks `is_active`, and uses `crm_profiles.role` for front-end navigation visibility. This is UI gating only; database authorization is separately based on JWT `app_metadata.crm_role`.
- The UI exposes a first-login password-change flow that updates `must_change_password` from the browser. The own-profile UPDATE policy currently permits the user's own profile row, so profile-field restrictions need to be designed at the database permission level, not only in the UI.
- Core CRM forms use `crm_contacts`, `crm_companies`, `crm_deals`, `crm_tasks`, and `crm_notes`. The standard form payload sets owner/creator IDs but does not explicitly set `tenant_id`; these tables currently have a database default of `crm_current_tenant_id()`. This default is currently tied to the JWT tenant claim and must be reconciled with the planned membership model.
- The dashboard performs count and list queries directly against core tables. Those queries depend on RLS to prevent cross-tenant disclosure; they do not provide an independent tenant filter.
- The current `main` branch still contains HERMANO orders and MS HOUSE BARBER UI/functions, including the `crm-hermano-sync` Edge Function invocation. The cleanup PR is not merged. These legacy modules are outside the loyalty SaaS authorization design and must not be mistaken for removed production code.

### Database findings

- All inspected `crm_*` tables have RLS policies, but the majority of tenant-data policies use the broad condition `app_metadata.crm_role = 'admin' OR tenant_id = crm_current_tenant_id()`. This is not suitable as-is once merchant administrators exist, because the old `admin` claim is a global bypass.
- The `crm_profiles` policies allow own-row SELECT and UPDATE. Its UPDATE `WITH CHECK` restricts the row ID and tenant ID but does not restrict updates to sensitive columns such as `role`, `is_active`, or `must_change_password`.
- `crm_profiles.role` currently accepts only `admin`, `manager`, `commercial`, and `user`; it does not represent the target Super Admin / Merchant Admin / Employee model.
- `crm_current_tenant_id()` reads `app_metadata.crm_tenant_id`. Tenant defaults on most core tables call this function. `crm_external_orders.tenant_id` and `crm_profiles.tenant_id` have no default.
- `crm_tenants` currently has a read policy for the old global admin or the current tenant; no browser-facing tenant create/update policy was identified in the policy inventory.
- Public booking policies still exist for legacy Barber tables. They are not to be removed as part of this read-only permissions audit.
- The CRM database has legacy integration and Barber objects still present. This audit does not delete or modify them.

### Required design decisions before SQL is drafted

1. Confirm the new membership relation as the source of truth for tenant roles, including whether one user may belong to multiple merchants.
2. Define the single Super Admin identity and a safe, server-managed bootstrap/update process that cannot lock out the current owner.
3. Define operation-level Employee permissions (read customers, award points, redeem rewards, etc.) rather than one broad employee role.
4. Define the tenant-creation and merchant-invitation flow, including how initial tenant ownership is established.
5. Decide how public customer QR enrollment and point requests are authenticated and rate-limited; these must not inherit merchant-admin permissions.
6. Inventory storage policies, views, grants, Edge Functions and any hidden/indirect data paths before finalizing the migration.

**Phase A status:** Core login, browser queries, core-table RLS policies, tenant defaults, and relevant helper function inspected. Storage, views, grants, complete Edge Function internals, and public customer flows remain to be inventoried. No migration has been written or applied.


## 8. Phase A — Storage, views, grants and Edge Functions audit (read-only)

Inspected the CRM Supabase project's catalogs, grants, RLS metadata and deployed Edge Function on 2026-12-08. No settings, code, policies, grants, secrets or data were changed.

### Storage

- The `storage` schema exists, but the Storage bucket query returned **zero buckets**.
- No policies were found on `storage.objects`.
- Therefore no tenant file-upload model currently exists. Before adding merchant logos, customer assets or loyalty-card media, create a deliberate bucket/folder convention and tenant-scoped Storage RLS policies. Do not enable broad public upload.
- This audit did not inspect or expose Vault secrets.

### Views

- No views or materialized views were found in the `public` schema.
- The only catalog views encountered were system/extension objects outside the application schema. No public view-based RLS bypass was identified.

### Table grants and RLS

- All 17 current public application tables have RLS enabled. `FORCE ROW LEVEL SECURITY` is false on these tables; table-owner/service-role behavior must be considered separately from ordinary client access.
- The `anon` database role still has table privileges on eight CRM tables: `crm_activity_log`, `crm_barber_appointments`, `crm_calendar_events`, `crm_document_items`, `crm_documents`, `crm_external_orders`, `crm_payments`, and `crm_products_services`. Several of these grants include INSERT/UPDATE/DELETE and are broader than the intended public surface.
- For the seven listed tables other than the legacy booking table, the inspected RLS policies target `authenticated`, not `anon`; the grants alone therefore do not prove anonymous data access. Nevertheless, least-privilege cleanup should revoke unnecessary anon table privileges after verifying each public integration dependency.
- The legacy `crm_barber_appointments` table has a separate public booking INSERT policy. Preserve this only if the old booking page still needs it; it should not be carried into the new loyalty platform.
- The earlier `REVOKE TRUNCATE` migration remains separate: it removed TRUNCATE from `anon` and `authenticated`, but it did not remove the other broad table grants described above.
- Function privileges inspected: `authenticated` has EXECUTE on `crm_current_tenant_id()`; no anon EXECUTE grant was returned for public-schema functions.

### Security-definer trigger function

- A legacy trigger function, `public.ms_house_validate_appointment()`, is marked `SECURITY DEFINER` and has a fixed `search_path` of `pg_catalog, public`.
- It validates a hard-coded MS House tenant, checks barber/service availability, recomputes price and duration, and checks appointment overlap.
- It is part of the legacy Barber booking path. Do not remove or modify it in this audit. Before any eventual cleanup, confirm the trigger dependency and the status of the booking page. For future functions, prefer a minimal trusted search path and fully schema-qualified object references.

### Deployed Edge Function: `crm-hermano-sync`

- One deployed function was found: `crm-hermano-sync`, ACTIVE, version 4, with `verify_jwt = true`.
- It reads server-side environment secrets (`SUPABASE_SERVICE_ROLE_KEY`, bridge URL and bridge secret); no secret values were retrieved or written into this document.
- It uses the service-role client to import/update HERMANO orders for a hard-coded HERMANO tenant. It checks custom JWT `app_metadata` claims for `crm_access`, role and/or the HERMANO tenant ID before allowing actions.
- The function decodes JWT claims in its code; the deployed gateway setting `verify_jwt = true` is important because the gateway is expected to validate the token before the function receives it. Keep that setting enabled. Any future rewrite should also validate the user/claims explicitly server-side and avoid relying on a decoded token unless its signature has been verified.
- The function has broad CORS (`Access-Control-Allow-Origin: *`). This is not by itself an authorization bypass, but should be narrowed to known application origins where practical.
- Because the cleanup branch/PR has not been merged and the function is still deployed, HERMANO integration remains present in the CRM Supabase project. This audit intentionally did not disable or delete it, and did not touch HERMANO FOOD's separate project.

### Prioritized follow-up before the loyalty SaaS migration

1. Review and narrow unnecessary `anon` table grants, after identifying any required public booking or integration paths.
2. Define and test the future Storage bucket and tenant-folder policy model before enabling uploads.
3. Retire legacy Barber public booking policies/function only after confirming the separate booking page is no longer required and after a reviewed migration/recovery plan.
4. Keep `crm-hermano-sync` isolated from the loyalty SaaS. Remove it only in a separately approved cleanup step after the CRM cleanup is merged and the integration dependency is confirmed obsolete.
5. Keep service-role secrets server-side; never place them in the browser or repository.
6. Complete the remaining audit of Auth hooks/configuration, Realtime policies and any external bridge/webhook dependencies before finalizing the permissions migration.

**Phase A status:** Core login, table RLS, Storage catalog/policies, public views, table grants, public function grants, security-definer trigger function and deployed Edge Function reviewed. No production changes made. No SQL migration has been applied or prepared for production.


## 9. Phase A — Auth, Realtime and external integration audit (read-only)

Reviewed the CRM database catalog, Realtime publication, current `main/index.html`, Supabase security checks and deployed function inventory on 2026-12-08. No production settings, policies, code, users, sessions or data were changed.

### Auth

- The current CRM front end uses Supabase Auth email/password sign-in, password reset email, and a client-side `onAuthStateChange` listener for recovery flow.
- No non-internal database triggers were found on the `auth` schema tables. No database-side Auth trigger/hook was identified in the inspected catalog.
- The current Auth setup still relies on the legacy username-to-email mapping described in Phase A. It is not an acceptable merchant signup/invitation model for the SaaS.
- Supabase's Security Advisor reports **Leaked Password Protection Disabled**. This should be enabled in the Auth dashboard before public merchant/customer onboarding.
- The available project/database inspection tools do not expose the complete Auth dashboard configuration (providers, email/OTP templates, redirect allow-list, rate limits, MFA enforcement, CAPTCHA/bot protection, or configured Custom Access Token Hooks). These settings remain **unverified** and must be checked in Supabase Dashboard before implementation. Absence of a database trigger does not prove that no dashboard-configured Auth hook exists.
- No public customer signup, QR claim, phone OTP verification or loyalty-card flow was found in the reviewed CRM `main/index.html`. Those flows must be designed explicitly; do not reuse merchant login or grant customer accounts merchant permissions.

### Realtime

- The `supabase_realtime` publication exists, but it currently contains **zero published tables**.
- The reviewed CRM front-end source contains no active `channel()`, `postgres_changes` or `subscribe()` usage. The application currently relies on ordinary requests/refreshes rather than database Realtime subscriptions.
- No Realtime Broadcast/Presence application policies or custom Realtime triggers were identified in the inspected project objects.
- For the loyalty SaaS, Realtime is optional, not a prerequisite. If later used for live point balances, cashier updates or merchant notifications, use private tenant-scoped channels and explicit authorization; do not publish all tenant tables indiscriminately.

### External integrations and database automation

- The only deployed Supabase Edge Function remains `crm-hermano-sync`. Its source calls a server-configured external HERMANO bridge URL using a server-side bridge secret, and uses the CRM project's service-role key server-side. The actual bridge URL/secret values were not retrieved.
- No user-table Auth triggers or database webhook/HTTP trigger functions were found in the inspected non-internal trigger inventory.
- The current CRM browser code invokes `crm-hermano-sync` for HERMANO order synchronization/status updates. The reviewed source did not show an active Stripe/payment gateway, WhatsApp API, SMS provider, or loyalty/customer API integration.
- The GitHub code search did not return indexed results for additional webhook/bridge/payment integration terms; this is not proof that no external dependency exists. The repository source and deployed Edge Function inventory remain the primary evidence.
- HERMANO bridge dependency must remain untouched until the CRM cleanup and integration retirement are separately approved. HERMANO FOOD's own website/project remain out of scope.

### New security and readiness items

1. Enable Supabase Leaked Password Protection.
2. Manually verify Auth providers, email/phone OTP settings, redirect URLs, rate limits, CAPTCHA/bot protection, MFA policy and Custom Access Token Hook configuration in the Dashboard.
3. Replace username alias login with a secure invitation and merchant onboarding flow before opening registration.
4. Design customer phone verification and QR enrollment as a separate, rate-limited public flow with minimal privileges.
5. Keep Realtime disabled for now unless a clear product requirement justifies it; when introduced, use private tenant-scoped authorization.
6. Map and document the HERMANO bridge dependency before any removal; do not expose its environment secrets.

**Phase A status:** The read-only audit now covers current front-end Auth usage, visible Auth database triggers, Auth security advisory, Realtime publication and client usage, database automation triggers, and the deployed external integration. Auth Dashboard settings and the external bridge's remote implementation remain unverified because they are not exposed by the inspected interfaces. No production changes were made, and no migration has been prepared or applied.
