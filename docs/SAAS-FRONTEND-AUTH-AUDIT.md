# SaaS Frontend Authorization Audit

**Status:** Read-only audit notes; no application code or database changes.
**Reviewed branch:** `saas/permissions-design`
**File reviewed:** `index.html` (current CRM core after the separate cleanup branch).

## 1. Login and session flow

Observed:
- Login calls `sb.auth.signInWithPassword()`.
- If the input contains `@`, it is treated as an email. Otherwise `admin` maps to a hard-coded admin email and every other username is transformed into `<username>@younes-crm.internal`.
- After Auth succeeds, the client fetches `crm_profiles` by Auth user ID.
- Login is rejected when no profile is found or `is_active` is false.
- The client stores the full profile object in a global `profile` variable.
- `onAuthStateChange` handles password recovery.
- Forgot-password uses the entered email, but a non-email username falls back to the hard-coded admin email.

Implications:
- Hard-coded single-admin login behavior is not suitable for self-service merchant signup.
- The synthetic username-to-email convention is undocumented and should not become the merchant onboarding contract.
- The UI must not trust a client-loaded profile role as the authorization boundary. It may be used for presentation only.
- A future SaaS login should resolve the authenticated user's active tenant membership(s) through a trusted, RLS-protected path and support explicit tenant selection if multiple memberships are allowed.

## 2. Profile and role usage

Observed:
- Login checks `profile.is_active`.
- The `Gestion des sociétés` navigation item is shown/hidden using `profile.role === 'admin'`.
- The societies page repeats a client-side `profile.role` check.
- The password-change flow updates `crm_profiles.must_change_password` directly from the browser.
- The current role is not used to decide the visibility of the normal contacts/companies/deals/tasks/notes CRUD screens.

Implications:
- Hiding a navigation item is not security enforcement; the database policy must independently reject unauthorized requests.
- `must_change_password` should be updated through a narrow, safe self-service policy or trusted function. It should not require allowing broad self-updates to sensitive profile fields.
- The new roles (platform super admin, merchant admin, employee) need an explicit frontend capability map for UI visibility, but RLS remains authoritative.

## 3. Tenant data access and CRUD

Observed:
- The generic data pages use direct Supabase client queries against `crm_contacts`, `crm_companies`, `crm_deals`, `crm_tasks`, and `crm_notes`.
- Reads use `select('*')`; dashboard counters and recent lists also query tenant-owned tables directly.
- Creates and updates use direct browser-side `insert()` / `update()`.
- The UI sets `owner_id = profile.id` for companies, contacts and deals; `created_by = profile.id` for tasks and notes.
- The UI does not explicitly set `tenant_id` in payloads. Existing table defaults use `crm_current_tenant_id()`, which reads the JWT `app_metadata.crm_tenant_id`.
- Deletes are direct browser-side `delete()` calls and rely entirely on RLS.

Implications:
- The current direct-client model can be retained only if every table has correct tenant-membership RLS and every write has safe defaults/constraints.
- Do not rely on `owner_id` or frontend filters as a tenant isolation mechanism.
- The tenant assignment must come from a trusted membership/claim mechanism, not a user-supplied form value.
- Employee permissions require operation-specific policies; current broad `FOR ALL` tenant policies do not express a least-privilege employee model.
- Before onboarding merchants, audit every table and relationship, including foreign-key references (for example contact/company/deal links), to prevent cross-tenant references.

## 4. Platform tenant management

Observed:
- The societies page reads `crm_tenants` and lists tenant metadata.
- There is no tenant create/edit/activate/deactivate workflow in the reviewed UI.
- Access is hidden/shown based on `profile.role`, and the database SELECT policy currently grants access based on the old JWT `crm_role = admin` or matching current tenant ID.

Implications:
- Super Admin tenant management is not implemented as a complete workflow.
- Merchant admins must never receive the platform-wide tenant listing or global bypass.
- Tenant creation and membership provisioning should be atomic and server-controlled, not a browser sequence of loosely related inserts.

## 5. Required frontend work before SaaS launch

1. Replace hard-coded admin email and synthetic username login with a proper account identity flow.
2. Add a trusted session bootstrap that loads the user's active membership and permitted tenant context.
3. Add tenant switching only if multiple tenant memberships are supported; changing context must refresh the trusted authorization context.
4. Replace role-string checks with capability checks for UI presentation.
5. Keep all data access protected by RLS, including reads, writes, deletes, dashboard counts, and related-record selectors.
6. Ensure every insert obtains tenant ownership from a trusted source and rejects mismatched foreign-key references.
7. Replace direct sensitive profile updates with a narrow safe path.
8. Add onboarding flows for merchant signup, tenant creation, owner membership, and initial loyalty-program setup.
9. Add explicit employee management and permission assignment workflows.
10. Test the UI against separate test accounts and tenants before changing the production login path.

## 6. Non-goals and safety

- No code has been edited by this audit.
- No SQL, policies, claims, users, or records have been changed.
- No Production deployment or PR merge has occurred.
- This review does not certify the existing frontend as secure; it identifies dependencies that must be addressed before SaaS onboarding.
