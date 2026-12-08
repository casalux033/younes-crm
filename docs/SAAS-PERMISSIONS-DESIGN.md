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
