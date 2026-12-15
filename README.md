# CivicFix

> **Report. Resolve. Rebuild.**  
> AI-Powered Civic Issue Reporting and Smart Infrastructure Management System.

CivicFix is an enterprise municipal civic issue reporting and infrastructure governance platform modeled on municipal administrative systems (Brihanmumbai Municipal Corporation / BMC: 24 administrative wards grouped into 7 administrative zones and 12 civic departments).

---

## 1. Municipal Architecture & Administrative Hierarchy

CivicFix models realistic municipal governance where access is partitioned by **administrative wards** and **municipal departments**:

```
                  ┌──────────────────────────────────────────────┐
                  │          GOVERNMENT SUPER ADMIN              │
                  │   City-wide access · Creates accounts        │
                  │   Assigns wards/departments · Audit trail    │
                  └──────────────────────┬───────────────────────┘
                                         │
                   ┌─────────────────────┴─────────────────────┐
                   ▼                                           ▼
      ┌──────────────────────────┐               ┌──────────────────────────┐
      │  7 ADMINISTRATIVE ZONES  │               │ 12 MUNICIPAL DEPARTMENTS │
      │  Zones 1 through 7       │               │ Roads, SWM, Water, etc.  │
      └────────────┬─────────────┘               └─────────────┬────────────┘
                   │                                           │
                   ▼                                           ▼
      ┌──────────────────────────┐               ┌──────────────────────────┐
      │     24 BMC WARDS         │               │   DEPARTMENT OFFICERS    │
      │  Wards A through T       │◄─────────────►│ Assigned Dept + Ward(s)  │
      └────────────┬─────────────┘ (Intersection)└─────────────┬────────────┘
                   │                                           │
                   ▼                                           ▼
      ┌──────────────────────────┐               ┌──────────────────────────┐
      │      FIELD WORKERS       │               │     CIVIC COMPLAINTS     │
      │ Unique ID: GOV-WRK-xxxx  │──────────────►│ Ward + Department Scoped │
      │ Ward & Department Bound  │               │ Full Lifecycle Audit     │
      └──────────────────────────┘               └──────────────────────────┘
```

### The 4 User Roles

1. **Citizen (`CITIZEN`)**:
   - Independent self-registration and authentication.
   - Reports civic issues with descriptions, GPS location, auto-detected BMC ward, and photo.
   - Tracks resolution progress and can delete their own reports while still in `Submitted` status.

2. **Government Super Admin (`SUPER_ADMIN`)**:
   - City-wide oversight of all 24 wards, 7 zones, and 12 departments.
   - Master employee management: registers Department Officers and Field Workers, toggles active/inactive credentials, and reassigns wards/departments.
   - Inspects city-wide complaints and reviews immutable audit logs.

3. **Department Officer (`DEPARTMENT_OFFICER`)**:
   - Authorized strictly for their assigned department and authorized ward(s) (e.g. Roads Officer in Ward A).
   - **Intersection rule**: Cannot access complaints outside their department or outside their ward.
   - Verifies or rejects incoming complaints, assigns field workers from their ward team, and inspects photographic repair evidence to approve final `Resolved` status.

4. **Field Worker (`FIELD_WORKER`)**:
   - Identified by unique government employee ID (`GOV-WRK-xxxx`).
   - Receives tasks dispatched by their Department Officer within their ward.
   - Updates progress to `In Progress` and uploads before & after repair photographs (`Work Completed`).
   - **No self-resolution**: Field workers cannot mark complaints finally `Resolved`; their work must be verified and approved by the Department Officer.

---

## 2. 24 BMC Administrative Wards & 7 Zones

CivicFix includes all 24 official administrative wards of Mumbai:

| Zone | Ward Code | Ward Name & Office | Key Areas Covered |
|---|---|---|---|
| **Zone 1** | `A` | Colaba / Fort Ward | Colaba, Cuffe Parade, Fort, Nariman Point, Churchgate |
| **Zone 1** | `B` | Sandhurst Road Ward | Dongri, Bhendi Bazaar, Mandvi, Umerkhadi |
| **Zone 1** | `C` | Marine Lines Ward | Marine Drive, Kalbadevi, Pydhonie, Chira Bazaar |
| **Zone 1** | `D` | Grant Road Ward | Malabar Hill, Walkeshwar, Cumballa Hill, Tardeo, Girgaon |
| **Zone 1** | `E` | Byculla Ward | Byculla, Mazgaon, Dockyard Road, Nagpada, Agripada |
| **Zone 2** | `F_SOUTH`| Parel Ward | Parel, Sewri, Naigaon, Lalbaug, Wadala West |
| **Zone 2** | `F_NORTH`| Matunga Ward | Matunga, Sion, Wadala East, Hindu Colony, King's Circle |
| **Zone 2** | `G_SOUTH`| Elphinstone / Worli Ward | Worli, Lower Parel, Prabhadevi, Mahalaxmi |
| **Zone 2** | `G_NORTH`| Dadar / Dharavi Ward | Dadar, Dharavi, Mahim, Shivaji Park |
| **Zone 3** | `H_EAST` | Khar / Santacruz East Ward | Bandra East, Santacruz East, Kalina, Vakola |
| **Zone 3** | `H_WEST` | Bandra West Ward | Bandra West, Khar West, Santacruz West, Pali Hill |
| **Zone 3** | `K_EAST` | Andheri East Ward | Andheri East, Vile Parle East, Jogeshwari East, Marol, SEEPZ |
| **Zone 4** | `K_WEST` | Andheri West Ward | Andheri West, Juhu, Vile Parle West, Versova, Lokhandwala |
| **Zone 4** | `P_SOUTH`| Goregaon Ward | Goregaon West, Goregaon East, Aarey Colony, Bangur Nagar |
| **Zone 4** | `P_NORTH`| Malad Ward | Malad West, Malad East, Marve, Madh Island, Dindoshi |
| **Zone 5** | `L` | Kurla Ward | Kurla West, Kurla East, Sakinaka, Asalpha, Nehru Nagar |
| **Zone 5** | `M_EAST` | Govandi Ward | Chembur East, Govandi, Mankhurd, Deonar, Trombay |
| **Zone 5** | `M_WEST` | Chembur West Ward | Chembur West, Tilak Nagar, Mahul, Shell Colony |
| **Zone 6** | `N` | Ghatkopar Ward | Ghatkopar East, Ghatkopar West, Vidyavihar, Pant Nagar |
| **Zone 6** | `S` | Bhandup Ward | Bhandup, Kanjurmarg, Powai, Vikhroli, IIT Bombay |
| **Zone 6** | `T` | Mulund Ward | Mulund West, Mulund East, Nahur, Mithagar |
| **Zone 7** | `R_SOUTH`| Kandivali Ward | Kandivali West, Kandivali East, Charkop, Poisar, Lokhandwala Kandivali |
| **Zone 7** | `R_CENTRAL`| Borivali Ward | Borivali West, Borivali East, Gorai, Shimpoli, IC Colony |
| **Zone 7** | `R_NORTH`| Dahisar Ward | Dahisar West, Dahisar East, Mandapeshwar, Ketkipada |

---

## 3. 12 Municipal Departments

1. `ROADS` — Roads & Potholes
2. `SWM` — Solid Waste Management & Garbage
3. `WATER` — Water Supply & Pipelines
4. `DRAINAGE` — Sewerage & Drainage
5. `LIGHTING` — Streetlights & Electrical
6. `SWD` — Storm Water Drains & Flood Control
7. `TRAFFIC` — Traffic Signals & Signage
8. `GARDENS` — Tree Trimming & Public Parks
9. `HEALTH` — Public Health & Sanitation
10. `BUILDING` — Encroachments & Building Safety
11. `SAFETY` — Public Hazards & Emergency Response
12. `SERVICES` — Citizen Infrastructure & Other Services

---

## 4. Technology Stack

- **Frontend**: HTML5, CSS3, Vanilla JavaScript (ES6 Modules) — Pure standard web technologies, preserving existing styling and design tokens (`--primary: #176b47`).
- **Backend**: Node.js, Express.js
- **Database**: Firebase Realtime Database (`https://civicfix-32c0d-default-rtdb.firebaseio.com`)
- **Authentication**: Firebase Authentication (Email/Password, token verification, password reset emails)
- **File Storage**: Firebase Storage (citizen report photos, worker before & after photos)
- **Admin SDK**: Firebase Admin SDK v13 (modular imports: `firebase-admin/app`, `firebase-admin/auth`, `firebase-admin/database`, `firebase-admin/storage`)

---

## 5. Seeded Demo Accounts & Credentials

The database has been seeded with official demo accounts across all 24 wards:

| Role | Email | Password | Employee ID | Jurisdiction / Scope |
|---|---|---|---|---|
| **Super Admin** | `admin@civicfix.gov` | `AdminPass123!` | `GOV-ADM-0001` | Greater Mumbai (All 24 Wards, All Depts) |
| **Dept Officer** | `officer.a@civicfix.gov` | `OfficerPass123!` | `GOV-OFF-0001` | **Ward A** (Colaba/Fort), **ROADS** Department |
| **Field Worker** | `worker.a.1@civicfix.gov` | `WorkerPass123!` | `GOV-WRK-0001` | **Ward A**, **ROADS** Department |
| **Field Worker** | `worker.a.2@civicfix.gov` | `WorkerPass123!` | `GOV-WRK-0002` | **Ward A**, **ROADS** Department |
| **Citizen** | *Self-register via UI* | *Your password* | *Auto UID* | Citizen Dashboard |

*(In addition, all 24 wards have Department Officers `GOV-OFF-0001` to `GOV-OFF-0024` and 240 Field Workers `GOV-WRK-0001` to `GOV-WRK-0240` provisioned in the database).*

---

## 6. Installation & Running the System

### 1. Prerequisites
- Node.js v18+ (tested on Node v24.20.0)
- npm v9+

### 2. Service Account Key
Ensure `backend/serviceAccountKey.json` is present.

### 3. Start the Server (Frontend + Backend)
```bash
npm start
```
The server will start at:
- **Application Interface**: [http://localhost:3000](http://localhost:3000)
- **API Health Check**: [http://localhost:3000/api/health](http://localhost:3000/api/health)

### 4. Database Seeding Commands
To re-seed or verify the 24 wards, 7 zones, 12 departments, officers, workers, and sample lifecycle reports:
```bash
npm run seed
```
To create or update the Government Super Admin:
```bash
npm run seed:superadmin
```

### 5. Running Automated Security & API Tests
Run the comprehensive 35-test suite:
```bash
npm test
```

---

## 7. Security Architecture & Access Control Scenarios

CivicFix enforces 12 strict security rules verified by automated test suites:

1. **Super Admin Scope**: Can access complaints across all 24 wards and all 12 departments.
2. **Department Officer Intersection Rule**: An officer can ONLY access a report if **BOTH** the report's `departmentId` matches the officer's assigned department **AND** the report's `wardId` is in the officer's authorized wards. (e.g., Ward A Roads Officer cannot access Ward B Roads complaints or Ward A Water complaints).
3. **Field Worker Isolation**: Field workers can only access tasks explicitly assigned to their `assignedWorkerId` in their assigned ward.
4. **No Worker Self-Resolution**: Field workers cannot approve complaints as `Resolved`. They submit photographic proof to `Work Completed`, and the Department Officer verifies and marks `Resolved`.
5. **Citizen Privacy**: Citizens can only view and manage their own reported complaints.
6. **No Public Government Registration**: Public signup is restricted strictly to `CITIZEN`. Officer, worker, and admin roles cannot be self-assigned.
7. **Role Normalization**: Canonical uppercase enum roles (`SUPER_ADMIN`, `DEPARTMENT_OFFICER`, `FIELD_WORKER`, `CITIZEN`) are verified on every API call.
8. **Geolocation Ward Mapping**: Coordinates within Mumbai boundaries are automatically mapped to the appropriate BMC ward (`CONFIRMED`). Coordinates outside boundaries are flagged as `NEEDS_REVIEW`.
9. **Gemini AI Photograph Verification**: Multimodal Vision API validates that citizen report photographs depict genuine municipal infrastructure damage, flags irrelevance (selfies, memes, indoor rooms), verifies category alignment, and returns structured confidence scores and reasons.
10. **Automated Duplicate Detection & Safe Cleanup**: Submissions within the same ward, category, and close spatial/temporal proximity (or double-clicks) are automatically flagged as potential duplicates (`isDuplicate`, `duplicateOf`). A standalone script (`npm run cleanup:duplicates`) provides safe `--dry-run` and `--backup` capabilities.
11. **Realtime Synchronization**: Frontend dashboards maintain live WebSocket subscriptions to Firebase Realtime Database (`reports`), ensuring immediate multi-role dashboard synchronization as soon as reports are submitted, verified, assigned, or resolved.
12. **Tamper-Evident Audit Logging**: Administrative actions, worker assignments, status transitions, and role checks are written to `/auditLogs/{logId}`.

---

## 8. API Reference

### Public Master Data
- `GET /api/wards` — Returns all 24 BMC administrative wards (`wardId`, `wardName`, `displayName`, `city`, `state`, `country`, `isActive`).
- `GET /api/wards/:id` — Returns details for a specific ward.
- `GET /api/zones` — Returns all 7 administrative zones.
- `GET /api/departments` — Returns all 12 municipal departments.
- `GET /api/wards/pincodes` — Returns all 84 Mumbai PIN codes with ward and MLA mappings.
- `GET /api/wards/pincodes/:pincode` — Returns ward and MLA metadata for a specific PIN code (e.g. 400024 Kurla -> Ward L).
- `GET /api/health` — Returns system health and municipal service status.

### Authentication (`/api/auth`)
- `POST /api/auth/signup` — Citizen self-registration (`fullName`, `email`, `password`).
- `GET /api/auth/me` — Retrieves trusted profile, normalized role, employee ID, and ward/department assignments.
- `POST /api/auth/logout` — Ends user session.

### Citizen Reports (`/api/reports`)
- `POST /api/reports` — Submits a civic issue with photo, GPS coordinates, category, title, description, and ward mapping. Triggers Gemini AI vision verification and spatial duplicate checks.
- `GET /api/reports` — Retrieves role-scoped reports.
- `GET /api/reports/:id` — Retrieves a specific report.
- `PUT /api/reports/:id` — Updates pending report.
- `DELETE /api/reports/:id` — Deletes pending report and clears ward/user indexes.

### Department Officer (`/api/officer`)
- `GET /api/officer/reports` — Scoped complaints matching officer's department and ward.
- `GET /api/officer/team` — Field workers in officer's ward and department.
- `GET /api/officer/stats` — Ward department complaint metrics.
- `PUT /api/officer/reports/:id/verify` — Verifies or rejects a complaint (`status`, `severity`, `notes`).
- `PUT /api/officer/reports/:id/assign` — Assigns a worker from the officer's team (`workerId`, `instructions`).
- `PUT /api/officer/reports/:id/resolve` — Reviews repair evidence and marks `Resolved` or requests rework (`action`, `notes`).

### Field Worker (`/api/worker`)
- `GET /api/worker/tasks` — Tasks assigned strictly to the authenticated worker.
- `PUT /api/worker/tasks/:id/status` — Transitions status to `In Progress`.
- `POST /api/worker/tasks/:id/evidence` — Uploads before/after photos and notes; sets status to `Work Completed`.

### Government Super Admin (`/api/admin`)
- `GET /api/admin/stats` — City-wide complaint statistics.
- `GET /api/admin/employees` — Lists municipal personnel with filters (`role`, `wardId`, `departmentId`, `search`).
- `POST /api/admin/employees` — Registers new Department Officer or Field Worker.
- `PUT /api/admin/employees/:id/status` — Toggles employee active/inactive status.
- `PUT /api/admin/employees/:id/reassign` — Reassigns employee's ward and department.
- `GET /api/admin/audit-logs` — Retrieves security and administrative audit trail.

---

## 9. Realtime Database Structure

```
civicfix-32c0d-default-rtdb/
├── zones/                   # 7 Mumbai administrative zones
├── wards/                   # 24 BMC administrative wards (A through T)
├── pincodes/                # 84 Mumbai postal PIN codes with ward & MLA mappings
├── departments/             # 12 municipal departments
├── wardDepartments/         # 288 ward-department intersection mappings
├── users/{uid}/             # User profiles (role, employeeId, departmentId, wardId, isActive)
├── employeeDirectory/{uid}/ # Fast lookup directory of municipal employees
├── workerAssignments/{uid}/ # Worker active task references
├── reports/{reportId}/      # Civic complaints (status, wardId, departmentId, photoVerification, evidence)
├── wardIndexes/{wardId}/reportIds/{reportId} # Ward-based indexing for high-performance filtering
├── userReports/{uid}/{reportId}              # Citizen report index
├── auditLogs/{logId}/       # Immutable administrative audit log entries
└── systemSettings/          # Platform metadata and counters
```

---

## 10. CLI Utilities & Seeders

- `npm start`: Starts backend Express server on port 3000 and serves frontend.
- `npm run seed`: Seeds complete database (zones, wards, departments, PIN codes, officers, workers).
- `npm run seed:wards`: Idempotently inserts/syncs the 24 BMC administrative wards.
- `npm run cleanup:duplicates`: Runs duplicate report detection and cleanup (`--dry-run` or `--apply`).
- `npm test`: Runs end-to-end integration and security test suite.

---

## 10. License

ISC © CivicFix Team. Built for municipal civic governance.
