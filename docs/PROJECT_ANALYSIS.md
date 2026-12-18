# ThermalAI Mobile – Project Analysis (Phase 1)

Scope: read-only inspection of the existing web frontend (`D:\Projects\ADO_1\thermalai-gui`) and backend (`D:\Projects\ADO_1\thermalai-service`). No existing frontend or backend files were modified, no packages were installed, and no mobile features were implemented.

Coverage note: the backend has about 300 Python files. The endpoint inventory below covers auth, users, roles, permissions, inspections/thermal, and the web API client. Other modules are listed by router only. Items marked **UNVERIFIED** need a follow-up pass before Phase 5+.

---

## 1. Existing frontend architecture (thermalai-gui)

- **Stack:** Next.js 16.4.6, React 19.3.0, TypeScript 5, Redux Toolkit 2.13 + react-redux 9.3, Axios 1.20, Ant Design 6.6, Recharts 3.1, Plotly.js, Vitest 3.2. [package.json:24-47]
- **Routing:** App Router under `src/app/`. `src/proxy.ts` only checks for the session cookie (public: `/login`, `/forgot-password`, `/set-password`). It does **no role checks**. [src/proxy.ts:21-81]
- **API access:** Browser calls are same-origin (`BACKEND_BASE = ""`) with credentials. A BFF route `src/app/api/[...path]/route.ts` forwards to the FastAPI backend and attaches/refreshes backend tokens using an HttpOnly session cookie. The browser never holds the JWT. [src/api/apiClient.ts:1-7, 37-51, 105-150; src/app/api/[...path]/route.ts:10]
- **Feature layout:** `src/features/` (ThermalWorkbench, field-workspace, auth, ReportVersionHistory), `src/services/` (one module per domain), `src/store/slices/` (authSlice, menuSlice), `src/hooks/` (useUserEntitlements, useDefectClasses), `src/components/` (layout, common), `src/types/`, `src/utils/`.
- **Navigation:** `src/components/layout/AppSidebar.tsx` renders menu items from Redux `state.menu.items`, which come from the backend (`/api/menu` via `menuService.ts`). Sidebar shows role name from `user.role_name`. [AppSidebar.tsx:25-27, 151]
- **Thermal UI:** `src/features/thermal-workbench/ThermalWorkbench.tsx`, plus `src/features/field-workspace/ThermalResultsView.tsx`. Panel stats shown: min/avg/max °C (`panel.min_temp`, `panel.avg_temp`, `panel.max_temp`). Cable joints shown from `reportDetails.joint_analysis`. [ThermalWorkbench.tsx:368-385, 538-540]
- **Predictive maintenance (web):** `src/app/predictive-maintenance/page.tsx` renders only `FeaturePlaceholder`. It is **not implemented** in the web app. [predictive-maintenance/page.tsx:3-10]

## 2. Existing backend architecture (thermalai-service)

- **Stack:** Python, FastAPI, PostgreSQL (SQLAlchemy models), MinIO for object storage, JWT auth, scheduled reminders. [app/main.py:323-397]
- **Structure:** `app/main.py` mounts routers with no extra prefix (module prefixes form the API path). Middleware: trace-ID and CORS. Startup creates tables, seeds data, syncs endpoint permissions, and starts reminder scheduling. [app/main.py:323-415, 443-502]
- **Modules (app/modules/):** auth, users, roles, role_permissions, permissions, menu, clients, sites, site_layouts, assets, assets_configuration, configuration, configuration_versioning, inspections, inspection_bulk_upload, radiometric, severity_configuration, severity_profile, standards_profiles, tickets, approval_workflow, report_configuration, dashboard, customer_portal, competencies, contract_sla, notifications, audit_logs, files, upload_policies, recommendation_library, replacement_cameras, report_access_logs, email_notifications, crypto.
- **Core (app/core/):** `security.py` (JWT), `dependencies.py` (`get_current_user`, `require_permission`), `access.py` (permission + client/site scope), `permissions_catalog.py`, `encryption/` (payload encryption route), `minio_client.py`, `exceptions.py`, `middleware.py`.
- **Config:** `.env` exists (**not read**; secrets must stay out of the mobile repo).

## 3. API endpoint inventory

### 3.1 Auth – `/api/auth` [app/modules/auth/router.py]

| Method | Path | Auth | Notes |
|---|---|---|---|
| POST | `/api/auth/login` | Public | `LoginRequest` → `LoginResponse`; **sets refresh cookie** (router.py:103-156) |
| POST | `/api/auth/accept-invitation` | Public | router.py:158-172 |
| POST | `/api/auth/forgot-password` | Public | Email; sends OTP (router.py:175-188) |
| POST | `/api/auth/verify-reset-otp` | Public | 6-digit OTP → reset token (router.py:191-206) |
| POST | `/api/auth/reset-password` | Public | Clears refresh cookie (router.py:209-229) |
| POST | `/api/auth/refresh` | Refresh cookie | Rotates refresh cookie (router.py:232-296) |
| GET | `/api/auth/session` | Bearer | router.py:298-365 |
| POST | `/api/auth/activity` | Bearer | Extends session idle timer (router.py:368-435) |
| POST | `/api/auth/logout` | Refresh cookie | Succeeds even without cookie (router.py:438-467) |
| PUT | `/api/auth/change-password` | Bearer | router.py:470-490 |

### 3.2 Users – `/api/users` [app/modules/users/router.py]

| Method | Path | Permission |
|---|---|---|
| GET | `/api/users/entitlements` | Bearer (router.py:26-31) |
| GET | `/api/users/delegation-options` | USERS_CREATE (router.py:33-38) |
| POST | `/api/users` | USERS_CREATE (router.py:40-60) |
| GET | `/api/users` | USERS_VIEW, filters + pagination (router.py:62-90) |
| GET | `/api/users/search` | USERS_SEARCH_LIST_VIEW (router.py:92-112) |
| GET | `/api/users/count` | USERS_COUNT_LIST_VIEW (router.py:114-125) |
| GET | `/api/users/verified-site-engineers` | TICKETS_ASSIGN (router.py:127-134) |
| GET | `/api/users/{user_id}` | USERS_DETAILS_VIEW (router.py:136-142) |
| PUT | `/api/users/{user_id}` | USERS_UPDATE (router.py:144-165) |
| DELETE | `/api/users/{user_id}` | USERS_DELETE (router.py:167-181) |
| POST | `/api/users/{user_id}/resend-invitation` | USERS_RESEND_INVITATION_CREATE (router.py:184-204) |
| PATCH | `/api/users/{user_id}/status` | USERS_STATUS_PATCH – activate/deactivate (router.py:206-225) |

### 3.3 Roles, role permissions, permissions

- Roles: `GET /api/roles` (ROLES_VIEW), `GET /api/roles/options` (ROLES_OPTIONS_LIST_VIEW), `GET /api/roles/{id}` (ROLES_DETAILS_VIEW), `POST /api/roles` (ROLES_CREATE + root admin), `PUT /api/roles/{id}` (ROLES_UPDATE + root admin), `DELETE /api/roles/{id}` (ROLES_DELETE + root admin). [app/modules/roles/router.py:29-100]
- Role permissions: `GET /api/roles/{id}/permissions` (ROLES_PERMISSIONS_VIEW), `POST /api/roles/{id}/permissions` (ROLES_PERMISSIONS_CREATE + root admin), `DELETE /api/roles/{id}/permissions/{permission_id}` (ROLES_PERMISSIONS_DELETE + root admin). [app/modules/role_permissions/router.py:22-95]
- Permissions catalog: `GET /api/permissions`, `GET /api/permissions/modules`, `GET /api/permissions/{id}`, `POST`, `PUT`, `DELETE` (PERMISSIONS_* guards). [app/modules/permissions/router.py:24-124]

### 3.4 Inspections, workbench, thermal analysis – `/api/inspections` [app/modules/inspections/router.py:94-104]

Router prefixes: `/api/inspections`, `/api/workbench`, `/api/reports`.

| Method | Path | Permission | Purpose |
|---|---|---|---|
| GET | `/api/inspections/tickets` | INSPECTIONS_TICKETS_LIST_VIEW | Ticket list for inspections (router.py:138-158) |
| POST | `/api/inspections/{ticket_id}/start` | INSPECTIONS_START_CREATE + record scope | Start inspection (router.py:161-184) |
| GET | `/api/inspections/ticket/{ticket_id}` | INSPECTIONS_TICKET_DETAILS_VIEW | (router.py:187-198) |
| GET | `/api/inspections/{inspection_id}` | INSPECTIONS_DETAILS_VIEW | Detail; records access when APPROVED (router.py:443-476) |
| POST | `/api/inspections/{inspection_id}/qc` | INSPECTIONS_QC_CREATE | QC action (router.py:517-532) |
| PUT | `/api/inspections/{inspection_id}/report-draft` | INSPECTIONS_REPORT_DRAFT_UPDATE | (router.py:550-568) |
| GET | `/api/inspections/{inspection_id}/report-versions` | INSPECTIONS_REPORT_VERSIONS_VIEW | (router.py:412-424) |
| GET | `/api/inspections/{inspection_id}/report-versions/compare` | INSPECTIONS_REPORT_VERSIONS_COMPARE_VIEW | (router.py:426-441) |
| PUT | `/api/inspections/{inspection_id}/severity-profile` | INSPECTIONS_ANALYZE_CREATE | Assign severity profile (router.py:459-477) |
| POST | `/api/inspections/{inspection_id}/images/{image_id}/radiometric/extract` | INSPECTIONS_ANALYZE_CREATE | **FLIR extraction, backend-side** (router.py:709-722) |
| GET | `/api/inspections/{inspection_id}/radiometric` | INSPECTIONS_DETAILS_VIEW | Stored matrix + metadata (router.py:724-738) |
| POST | `/api/inspections/{inspection_id}/analyze` | INSPECTIONS_ANALYZE_CREATE | **Thermal analysis, backend-side** (router.py:840-858) |
| POST | `/api/inspections/{inspection_id}/joints/review` | INSPECTIONS_FINDINGS_REVIEW_CREATE | Engineer joint review (router.py:781-793) |
| POST | `/api/inspections/{inspection_id}/findings/review` | INSPECTIONS_FINDINGS_REVIEW_CREATE | (router.py:823-838) |

Image upload/replacement, findings-photo and workbench optical routes exist at router.py:479-515, 610-677, 680-707. **UNVERIFIED:** exact paths, size/type limits.

### 3.5 Other routers (paths verified by router file only; **UNVERIFIED** full mapping)

| Module | Router location |
|---|---|
| Sites | app/modules/sites/router.py:24-130 |
| Clients | app/modules/clients/router.py:25-252 |
| Assets | app/modules/assets/router.py:45-364 |
| Site layouts | app/modules/site_layouts/router.py:22-214 |
| Tickets | app/modules/tickets/router.py:71-884 |
| Approval workflow | app/modules/approval_workflow/router.py:28-157 |
| Report configuration | app/modules/report_configuration/router.py:23-338 |
| Dashboard (admin / engineer / export) | app/modules/dashboard/router.py:11-42; engineer_router.py:27-59; export_router.py:42 |
| Notifications | app/modules/notifications/router.py:17-50 |
| Competencies | app/modules/competencies/router.py:37-217 |
| Customer portal | app/modules/customer_portal/router.py:25-142 |
| Contract / SLA | app/modules/contract_sla/router.py:28-361 |
| Configuration (thermal camera profiles, etc.) | app/modules/configuration/router.py:93-650 |
| Bulk upload | app/modules/inspection_bulk_upload/router.py:33-402 |
| Upload policies | app/modules/upload_policies/router.py:13-27 |
| Menu | app/modules/menu/router.py (served by `menu/config.py`) |

### 3.6 Web-app endpoint usage (representative)

From `src/services/*.ts`: auth (`authService.ts:26-118`), clients (`clientService.ts:18-72`), asset types (`assetTypeConfigurationService.ts:23,103-230`), thermal camera profiles (`thermalCameraProfileService.ts:17-101`), permissions/roles/users (`permissionService.ts:15-51`, `roleService.ts:9-47`, `userService.ts:19-88`), tickets assignee suggestions (`assigneeSuggestionService.ts:17-25`), audit logs (`auditLogService.ts:69`). **Exception:** `inspectionService.ts:38` calls `NEXT_PUBLIC_SOLAR_AI_URL` directly for the AI service. The mobile app should go through the FastAPI backend only, as the web app's analysis flow does.

## 4. Authentication flow

1. `POST /api/auth/login` → JWT access token (claims: `user_id`, `sid`, `iat`, `exp`; **no roles or permissions in JWT**) in the response body. Opaque refresh token is stored hashed server-side and **sent only as an HttpOnly, SameSite=Lax cookie scoped to `/api/auth`**. [app/core/security.py:42-92; app/modules/auth/router.py:28-156]
2. Every protected call uses `Authorization: Bearer <jwt>`. `get_current_user` validates signature and claims, loads the active user and role, checks the server-side session, enforces idle timeout, and blocks write methods for AUDITOR. [app/core/dependencies.py:34-195]
3. Permissions are checked per request by `require_permission(name)` → `has_permission`. Root ADMIN bypasses named checks. Grants are loaded live from the DB. [app/core/dependencies.py:220-272; app/core/access.py:50-109]
4. Refresh: `POST /api/auth/refresh` (cookie) rotates the cookie. Logout revokes the cookie-bound session.
5. Password reset: email → 6-digit OTP → reset token → new password. Password policy: 12+ chars, upper, lower, digit, special. [app/modules/auth/schemas.py:18-46, 88-147]
6. No login MFA is evident. [app/modules/auth/]

**Mobile implication (decision needed):** the web app relies on a BFF and an HttpOnly cookie. React Native does not provide a reliable browser-style cookie jar for this flow. The backend currently returns the refresh token **only** as a cookie. Options are listed in section 10.

## 5. Role and permission mapping

- **Role names are DB-managed.** Code recognises: `ADMIN` (root), `AUDITOR`, `SITE_ENGINEER` / `FIELD_ENGINEER`, `PARTNER`, `CUSTOMER`. `SUPER_ADMIN` appears in some service logic. [app/core/access.py:18-40; app/modules/roles/seed_permissions.py:188-210]
- Seed grants: SITE_ENGINEER/FIELD_ENGINEER receive manufacturer/model permissions; CUSTOMER receives seven customer-portal permissions. [seed_permissions.py:31-43, 188-247, 293-347]
- **No role-to-permission matrix exists in the repo.** `D:\Projects\ADO_1\api-endpoint-permissions.csv` (326 rows: Module, Method, Endpoint, Permission) maps each endpoint to the permission it requires. It does not map roles to permissions. Actual grants are database state. Mobile must not hardcode assumed grants; it should read `/api/users/entitlements` and `/api/menu` at runtime.
- **AUDITOR** is a backend role that is **not** in the four roles in the spec. Needs confirmation.
- **Client/site scope** is separate from permissions: `UserAccessScope` holds client and optional site grants; `*_VIEW_ALL` does not override scope restrictions. [app/modules/users/access_scopes.py:1-17; app/core/access.py:141-240]
- **Menu:** `MENU_CONFIG` shows an item when the user has **any** listed permission. Root ADMIN sees all. [app/modules/menu/service.py:10-69; app/modules/menu/config.py]
- Menu visibility is a UI gate only. The backend endpoint checks are authoritative.

## 6. Business workflow

1. **Ticket** created (tickets module; status and priority are string columns). Assignment uses `/api/users/verified-site-engineers` (TICKETS_ASSIGN). [app/modules/tickets/models.py:19-100]
2. **Inspection start:** `POST /api/inspections/{ticket_id}/start` creates inspection(s) for the ticket. [inspections/router.py:161-184]
3. **Image capture/upload** of thermal (FLIR) images to inspection. [inspections/router.py:479-515]
4. **FLIR radiometric extraction (backend):** `POST .../radiometric/extract`. Downloads the image from MinIO, reads embedded thermal data and calibration, converts to °C, and stores a float32 matrix. Inputs include emissivity, distance, reflected and atmospheric temperature, window temperature/transmission, humidity. [app/modules/radiometric/service.py:46-133; flir_adapter.py:87-185]
5. **Analysis (backend):** `POST .../analyze` → AI service call (configured in the backend) → joint and panel results mapped (`map_joint_analysis`). [app/modules/inspections/service.py:2003-2180]
6. **Classification:** `classify_analysis` (panel: max − avg delta) and `classify_joint_analysis` (joint: max − legacy reference delta), using the saved severity profile snapshot. [app/modules/inspections/thermal_severity_classifier.py:127-211]
7. **Engineer review:** `POST .../joints/review`, `.../findings/review`, `PUT .../report-draft`. [router.py:550-568, 781-838]
8. **QC and approval:** `POST .../qc`; admin review; approval-workflow module. Exact status transitions and approval-step rules are **UNVERIFIED**. [router.py:201-225, 517-568]
9. **Report:** report versions, comparison, PDF generation via report modules. **UNVERIFIED** PDF endpoint path.
10. **Customer portal** consumes released reports and dashboards (customer_portal module).

**Important:** the backend is the source of truth for thermal results. Mobile must call the endpoints above and must not re-implement FLIR conversion, emissivity handling, or classification.

**Unverified:** whether panel min/max/avg and hotspot values come from the AI service or from backend code. Backend code does not contain a separate min/max/avg function in the files inspected. [thermal_report_data.py:6-48]

## 7. Mobile architecture proposal

- **Stack (per spec):** React Native 0.89.1 + React 19.3.0 (already in `ThermalAIMobile/package.json`), TypeScript, React Navigation, Axios, React Native Paper (or equivalent), Safe Area Context (already installed), Vector Icons, React Hook Form + Zod, Zustand, a secure-storage library, Image Picker/Camera, document picker.
- **Layers:**
  - `src/config/` – environment-specific base URL (no secrets in source).
  - `src/api/apiClient.ts` – Axios instance, bearer header, 401 → refresh, timeouts, normalised errors.
  - `src/api/endpoints.ts` – typed endpoint constants matching section 3.
  - `src/services/` – domain services (auth, users, inspections, thermal, tickets, reports).
  - `src/store/` – Zustand: auth session, entitlements, menu.
  - `src/navigation/` – RootNavigator chooses Auth / role navigator based on `/api/users/entitlements` + `/api/menu`.
  - `src/screens/…` and `src/components/…` per spec section 9.
- **Auth state:** JWT in memory; refresh token in Android Keystore-backed secure storage (see section 10 decision).
- **Thermal:** uploads via multipart to the backend; results rendered from backend JSON; no client-side temperature math.
- **Navigation:** built from backend `/api/menu` (permission-filtered) rather than hardcoded role menus. Spec menus are treated as proposals.

## 8. Dependency recommendations

| Need | Recommendation | Notes |
|---|---|---|
| Navigation | `@react-navigation/native`, `native-stack`, `bottom-tabs`, `react-native-screens`, `react-native-safe-area-context` (already present) | Compatible with RN 0.89 |
| HTTP | `axios` | Spec-mandated |
| UI | `react-native-paper` | Confirm RN 0.89 support before install |
| Icons | `react-native-vector-icons` **or** `react-native-svg` + curated icons | Vector Icons needs native linking check |
| Forms | `react-hook-form`, `zod`, `@hookform/resolvers` | |
| State | `zustand` | |
| Secure storage | `react-native-keychain` (Android Keystore) | Check version compatibility |
| Camera / gallery | `react-native-image-picker` (or `react-native-vision-camera` if live capture is needed) | Check Android permissions manifest |
| Documents / PDF | `@react-native-documents/picker`, `react-native-blob-util` or `react-native-fs` for download, Android intent for open/share | Verify before choosing |
| Date/time | Use `Intl`/`date-fns` only if needed | Web uses `X-Timezone` header and IST formatting; mobile must send the same header |

Install nothing until Phase 2 approval.

## 9. Implementation phases

Matches spec section 12. Phase 1 is this document.

- **Phase 2:** foundation – dependencies, theme, `apiClient`, secure storage, navigation skeleton.
- **Phase 3:** auth (login, logout, forgot/reset, change password, session expiry) + role-based navigation.
- **Phase 4:** dashboards per role (use backend dashboard endpoints).
- **Phase 5:** Inspections, Sites, Schedule.
- **Phase 6:** Thermal Workbench (capture, upload, analyze, results).
- **Phase 7:** Findings, Reports, Tickets.
- **Phase 8:** Users, Roles, Clients, Partners.
- **Phase 9:** Notifications, Predictive Maintenance, Configuration.
- **Phase 10:** testing, performance, security, release (Android build).

## 10. Identified risks and missing information

**Decisions needed before Phase 2:**

1. **Refresh token on mobile.** Backend sends the refresh token only as an HttpOnly cookie (`/api/auth`). Options:
   a. Mobile keeps a cookie jar (fragile in RN; needs testing).
   b. Backend adds a mobile-specific response field or header (backend change; needs your explicit permission).
   c. Mobile re-logs in when the access token expires (simplest; worse UX).
2. **AUDITOR role.** Exists in backend, absent from the spec's four roles. Should mobile support it? Read-only?
3. **Predictive maintenance.** Web is a placeholder. Backend has a `PREDICTIVE_MAINTENANCE_VIEW` menu permission but no module. Should mobile show a placeholder, or wait for a spec?
4. **Partner role.** Web has `/partners`, but the backend role/permission and scope model for partners is not confirmed. Needs the partner permission set.
5. **Role matrix.** Permissions are DB-driven. `api-endpoint-permissions.csv` gives endpoint→permission mappings (326 rows, covering Configuration, Inspections, Tickets, Severity, Bulk upload, Contracts/SLA, Assets, Clients, Users, Sites, Approval, Roles, Notifications, Audit). It does not give role→permission grants. Do you have an export of role grants (from the DB `roles`/`role_permissions` tables)?
6. **Environment base URLs.** Dev/staging/prod API hosts and Android emulator networking (e.g., `10.0.2.2`) are needed. No production values will be stored in the repo.

**Technical risks:**

- Menu visibility is UI-only; the mobile app must treat 403 responses as normal states.
- Thermal analysis is long-running; mobile needs polling or progress handling. Confirm whether `/analyze` is synchronous. **UNVERIFIED**.
- Large FLIR uploads: size limits are in `upload_policies` and `files`. **UNVERIFIED**.
- CORS is not relevant to native apps, but the backend CORS list (app/main.py:406-415) should be checked if a mobile web view is used.
- The web app uses a BFF (`/api/[...path]`). Mobile calls FastAPI directly, so any BFF-only behaviour (cookie rewriting, token attach) must be reproduced in the mobile client or confirmed unnecessary.
- Logout without refresh cookie returns success and does not revoke the bearer session. [app/modules/auth/router.py:438-467]
- Route-level role enforcement is absent in the web proxy; mobile must not rely on client-side checks alone.
- Secrets: `thermalai-service\.env` contains secrets. It was not read and must not be copied into the mobile project.

**Unverified / still to inspect (Phase 2–5 prerequisites):**

- Full route inventory for sites, clients, assets, tickets, approval-workflow, reports, dashboard, notifications, competencies, customer portal, configuration.
- Exact ticket status/priority values and comment/history endpoints.
- PDF generation and download endpoints; released-report storage.
- Image upload endpoint paths, size and MIME limits.
- Exact menu permission sets per role (`app/modules/menu/config.py`).
- Whether `/api/inspections/{id}/analyze` is synchronous.
- The meaning of the `encryption/` route (`app/core/encryption/route.py`) and whether mobile must use it for payloads.
