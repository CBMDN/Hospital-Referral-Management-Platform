# Hospital Referral Management Platform

A real-time, full-stack web platform that manages emergency patient referrals from local health facilities into **Ndola Teaching Hospital (NTH)**. A referring clinician submits a structured referral, the system triages the patient automatically, and the ER, blood bank and relevant specialty teams are alerted before the ambulance arrives.

> **Status:** working prototype. Triage thresholds and routing rules must be reviewed and approved by clinical staff before any real patient use.

## 📋 Table of Contents

* [About the Project](#about-the-project)
* [Features](#features)
* [Technologies Used](#technologies-used)
* [System Requirements](#system-requirements)
* [Installation Guide](#installation-guide)
* [Database Setup](#database-setup)
* [Usage Guide](#usage-guide)
* [File Structure](#file-structure)
* [Security Features](#security-features)
* [Troubleshooting](#troubleshooting)

## About the Project

Referrals between facilities are often made by phone, with incomplete information and no visibility of the patient while in transit. This platform replaces that with one shared workflow:

1. A referring facility fills in a standard referral: brief history, provisional diagnosis, vitals and initial management.
2. The triage engine scores the patient and assigns a priority (Red, Orange, Yellow, Green).
3. The referral centre acknowledges the case and dispatches the nearest available ambulance.
4. The ER, blood bank, theatre, ICU and the specialty teams that match the clinical pathway are notified automatically.
5. The patient is tracked through pickup, transit, arrival, handover and care until an outcome is recorded.

**Referring facilities supported:** New Masala, Chipulukusu, Kalewa Barracks, Chawama Level 2, Mushili Level 2, St Dominic's, Dangote, Masaiti, Thomson Hospital and Roan.

**NTH services covered:** Emergency Department with co-management from Surgery (orthopaedics, general surgery, neurosurgery, urology, ophthalmology, ENT, dental), Internal Medicine (cardiology, neurology, infectious diseases) and Obstetrics and Gynaecology.

## Features

**Referral and triage**
- Structured referral form: patient details, brief history, provisional diagnosis (ICD-10 suggestions), vitals, treatments given with dose and time, investigations
- Automatic triage score (TEWS-based) with emergency overrides for low SpO₂, low GCS, low glucose and obstetric emergencies
- Pathway routing: trauma, head injury and neuro, obstetric, cardiac, acute abdomen, urology, eye/ENT/dental, infectious disease, general medical
- Blood requirement flag (units and group) that triggers a blood bank pre-alert

**Workflow and tracking**
- Status lifecycle: `submitted → acknowledged → dispatched → picked up → en route → arrived → handed over → under care → closed`, with declined and cancelled branches
- Ambulance dispatch with availability tracking and ETA
- ER acceptance with resus bay assignment
- New vitals during transport re-score the patient and alert all teams if they deteriorate
- Full timeline and audit trail for every referral

**Collaboration**
- Live incoming-patients board, sorted by priority and updated instantly over WebSockets
- Role-specific actions: each user sees only the buttons they are allowed to use
- Notification log per department
- Admin analytics endpoint: referrals per facility, red cases and average acknowledgement time

**Reliability**
- Offline-first referral form: if there is no connection, the referral is stored on the device and sent automatically when the connection returns
- Safe retries: each referral carries a unique ID so offline retries never create duplicates
- Responsive layout for phones and desktops, light and dark mode

## Technologies Used

| Layer | Technology |
|---|---|
| Frontend | React 18, Vite, plain CSS |
| Backend | Node.js, Express |
| Real-time | Socket.IO |
| Database | PostgreSQL |
| Authentication | JSON Web Tokens (JWT), bcryptjs |
| Security middleware | Helmet, CORS |

## System Requirements

- **Node.js** 18 or newer
- **npm** 9 or newer
- **PostgreSQL** 14 or newer (with the `psql` command-line tool)
- **Git**
- A modern browser (Chrome, Edge, Firefox, Safari)

## Installation Guide

**1. Clone the repository**

```bash
git clone https://github.com/CBMDN/referral-platform.git
cd referral-platform
```

**2. Install backend dependencies**

```bash
cd server
npm install
```

**3. Configure environment variables**

```bash
cp .env.example .env
```

On Windows Command Prompt use `copy .env.example .env`. Then edit `server/.env`:

```env
DATABASE_URL=postgres://postgres:YOUR_PASSWORD@localhost:5432/referrals
JWT_SECRET=replace-with-a-long-random-string
PORT=4000
CLIENT_ORIGIN=http://localhost:5173
```

**4. Install frontend dependencies**

```bash
cd ../client
npm install
```

Set up the database next (see below), then start both servers.

**5. Start the API** (terminal 1)

```bash
cd server
npm run dev
```

The API runs at `http://localhost:4000`. Check `http://localhost:4000/api/health`.

**6. Start the web app** (terminal 2)

```bash
cd client
npm run dev
```

Open `http://localhost:5173`.

## Database Setup

**1. Create the database**

```bash
psql -U postgres -c "CREATE DATABASE referrals;"
```

**2. Create the tables and load reference data** (run from the project root)

```bash
psql -U postgres -d referrals -f database/schema.sql
psql -U postgres -d referrals -f database/seed.sql
```

This creates all tables and loads the 10 referring facilities, NTH departments and 3 sample ambulances.

**3. Create demo user accounts** (development only)

```bash
cd server
npm run db:users
```

**Demo accounts** (password for all: `Passw0rd!`)

| Email | Role |
|---|---|
| referrer@demo.zm | Referring facility (Chipulukusu) |
| coord@demo.zm | Referral centre |
| ambulance@demo.zm | Ambulance crew |
| er@demo.zm | Emergency department |
| blood@demo.zm | Blood bank |
| ortho@demo.zm | Orthopaedics (specialty team) |
| obgyn@demo.zm | Obstetrics and Gynaecology (specialty team) |
| admin@demo.zm | Administrator |

**Database overview**

| Table | Purpose |
|---|---|
| `facilities`, `departments` | Referring sites and NTH departments |
| `users` | Staff accounts with role, facility and department |
| `ambulances` | Fleet and availability |
| `referrals` | Patient, clinical content, triage result, status, outcome |
| `vitals` | Multiple vital sign sets per referral, with source and time |
| `treatments` | Treatments given before referral |
| `referral_departments` | Which departments were alerted (controls visibility) |
| `referral_events` | Append-only audit trail of status changes |
| `notifications` | Alerts sent to each department |

## Usage Guide

Try the full flow with the demo accounts, using a different browser or a private window for each role.

1. **Referring facility** (`referrer@demo.zm`): click **New referral**. Enter a patient, for example a trauma case with BP 85 systolic, pulse 125, and "Patient may need blood" ticked. Click **Send referral**. The triage result and the departments notified are shown.
2. **Referral centre** (`coord@demo.zm`): open the referral, click **Acknowledge**, then **Dispatch ambulance** and pick an available plate and ETA.
3. **ER** (`er@demo.zm`) and **Blood bank** (`blood@demo.zm`): the case appears on their boards live. The ER enters a resus bay and clicks **Accept patient**. The blood bank sees a reduced view containing what it needs to prepare products.
4. **Ambulance** (`ambulance@demo.zm`): click **Patient picked up**, then **En route**. Use **Record new vitals** to add readings. Worse readings upgrade the triage category and alert every team.
5. **ER:** click **Arrived** (if not already set), **Handover done**, **Start care**, then **Close with outcome** and record admitted, theatre, ICU, discharged, transferred or died.
6. **Specialist** (`ortho@demo.zm`): sees only referrals routed to orthopaedics.
7. **Admin** (`admin@demo.zm`): sees all referrals. Analytics are available at `GET /api/analytics`.

**Triage categories:** Red (immediate), Orange (very urgent), Yellow (urgent), Green (routine).

**Main API endpoints**

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/api/auth/login` | Sign in |
| POST | `/api/referrals` | Create a referral |
| GET | `/api/referrals` | List referrals visible to the user's role |
| GET | `/api/referrals/:id` | Referral detail with vitals and timeline |
| POST | `/api/referrals/:id/status` | Move to the next status |
| POST | `/api/referrals/:id/er-response` | ER accepts and assigns a bay |
| POST | `/api/referrals/:id/vitals` | Add vitals and re-triage |
| GET | `/api/meta` | Facilities, specialties, pathways |
| GET | `/api/ambulances` | Fleet list (centre and admin) |
| GET | `/api/notifications` | Department alert log |
| GET | `/api/analytics` | Admin statistics |

## File Structure

```
referral-platform/
├── README.md
├── database/
│   ├── schema.sql              # tables, types, indexes
│   └── seed.sql                # facilities, departments, ambulances
├── server/
│   ├── package.json
│   ├── .env.example
│   └── src/
│       ├── index.js            # Express app and Socket.IO setup
│       ├── db.js               # PostgreSQL pool and transactions
│       ├── seed-users.js       # demo accounts
│       ├── middleware/
│       │   └── auth.js         # JWT check and role guard
│       ├── routes/
│       │   ├── auth.js         # login, current user, create users
│       │   ├── referrals.js    # referral lifecycle
│       │   └── meta.js         # reference data, notifications, analytics
│       └── services/
│           ├── triage.js       # triage scoring and pathway routing
│           └── notify.js       # notification records and live broadcast
└── client/
    ├── package.json
    ├── vite.config.js          # dev proxy to the API
    ├── index.html
    └── src/
        ├── main.jsx
        ├── App.jsx             # shell, navigation, offline sync
        ├── api.js              # API client, socket, offline queue
        ├── styles.css
        └── pages/
            ├── Login.jsx
            ├── ReferralForm.jsx
            └── Dashboard.jsx   # live board and referral detail
```

## Security Features

- **Authentication:** JWT tokens that expire after 12 hours, verified on every API request and on every WebSocket connection
- **Password storage:** hashed with bcrypt, never stored in plain text
- **Role-based access control:** seven roles, with status changes restricted by role and current status
- **Data minimisation:** the blood bank receives a reduced clinical view; specialists see only referrals routed to their department; referring facilities see only their own referrals
- **SQL injection prevention:** all queries use parameterised statements
- **Transactions:** referral creation, dispatch and status changes update related records atomically
- **HTTP hardening:** Helmet security headers and a restricted CORS origin
- **Audit trail:** every status change is recorded with user and timestamp
- **Idempotent submissions:** a unique client ID prevents duplicate referrals on retry

**Before using with real patient data**
- Have clinicians review and approve `server/src/services/triage.js`, and add a paediatric scale (ETAT or PEWS) for children
- Delete the demo accounts and use a long random `JWT_SECRET`
- Serve everything over HTTPS and enable database backups
- Host and handle data in line with Zambia's Data Protection Act, 2021 and hospital policy
- Add an SMS gateway fallback in `services/notify.js` for areas with poor data coverage

## Troubleshooting

**`psql: command not found`**
PostgreSQL's command-line tools are not on your PATH. Add PostgreSQL's `bin` folder to PATH, or run the commands from the SQL Shell (psql) that installs with PostgreSQL.

**`password authentication failed for user "postgres"`**
The password in `DATABASE_URL` does not match your PostgreSQL password. Update `server/.env`.

**`type "user_role" already exists` when running `schema.sql` again**
The schema was already applied. To start fresh, run:
```bash
psql -U postgres -d referrals -c "DROP SCHEMA public CASCADE; CREATE SCHEMA public;"
```
Then run `schema.sql` and `seed.sql` again, followed by `npm run db:users`.

**`npm run db:init` fails**
That script reads `DATABASE_URL` from your shell, not from the `.env` file. Use the direct `psql` commands in [Database Setup](#database-setup) instead.

**Login says "Email or password is incorrect"**
Run `npm run db:users` in the `server` folder to create the demo accounts. The password is `Passw0rd!` (capital P, zero).

**`secretOrPrivateKey must have a value`**
`JWT_SECRET` is missing. Check that `server/.env` exists and contains it, then restart the API.

**Page loads but nothing connects, or `ECONNREFUSED`**
The API is not running. Start it with `npm run dev` in `server` and check `http://localhost:4000/api/health`.

**`EADDRINUSE: address already in use :::4000`**
Another program is using port 4000. Stop it, or change `PORT` in `server/.env` and update the proxy targets in `client/vite.config.js`.

**CORS error in the browser console**
`CLIENT_ORIGIN` in `server/.env` must match the address in your browser exactly (for example `http://localhost:5173`).

**The board does not update live**
Check the API is running and that you are signed in. The board also refreshes itself every 30 seconds as a fallback.

**A referral sent offline did not appear**
Reconnect to the internet and keep the app open; the queued referral sends automatically. If you closed the app, open it again and sign in. The banner at the top shows how many are waiting.

**"That ambulance is not available"**
It is already assigned to another active referral. Choose another plate, or close the earlier referral so the ambulance is released.

## Author

**Christ Mulenga**
[GitHub](https://github.com/CBMDN) · [Portfolio](https://cbmdn.github.io) · christmulenga11@gmail.com

## License

Add a license of your choice (for example MIT) before sharing the code publicly.
