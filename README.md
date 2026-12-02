# CareSphere — Connected Healthcare & Medicine Reuse Platform

A working academic prototype based on the uploaded CareSphere CEP presentation. The project keeps the presentation's five stakeholder roles and its stated workflow:

1. Patient describes a health need or submits unused medicine details.
2. A verified doctor conducts a consultation, issues a prescription and reviews medicine eligibility.
3. Medicine validation checks name, strength, pack condition, storage condition and expiry.
4. Doctor-cleared medicine is made available to a verified NGO in the same city. Expired, recalled, damaged or poorly stored medicine is routed to a verified recycling outlet.
5. Status changes are stored as a medicine history / handover record.

## Included portals

- **Patient / User:** account creation, verified doctor discovery, appointment request, dedicated consultation messages, doctor-issued prescription view, unused medicine submission and status history.
- **Doctor:** separate account, profile with specialty/experience/fee, appointment inbox, dedicated consultation page, prescription entry and medicine approve/reject queue.
- **NGO:** verified partner portal showing only doctor-approved medicines matched to the NGO's city; accept donation and create a status record.
- **Medical Store:** verified partner portal showing doctor-issued prescriptions that have not yet been marked supplied.
- **Medicine Recycling Outlet:** verified portal for expired/recalled/damaged/poorly stored or doctor-rejected medicine; mark processing complete.
- **Admin:** verify or reject doctor, NGO, medical store and recycling outlet accounts. This supports the PPT's stated admin controls.

## Technology

- Frontend: HTML, CSS and JavaScript (responsive single-page interface).
- Backend: Node.js + Express REST API.
- Database: PostgreSQL.
- Authentication: password hashing with bcrypt and signed JWT sessions. Sign-in accepts the registered email address or phone number with the account password. City is collected at registration for location-based matching.
- Local database: Docker Compose.

This gives the prototype a real API and persistent relational database rather than browser-only `localStorage` data. For production, move JWTs to secure HttpOnly cookies, enforce HTTPS, add rate limiting and audit/security monitoring, and configure a managed PostgreSQL instance.

## Run locally

Requirements: Node.js 20+, npm and Docker Desktop (or another PostgreSQL 16 instance).

```bash
# 1. Open the project folder
cd caresphere

# 2. Create your local environment file
cp .env.example .env

# 3. Start PostgreSQL
 docker compose up -d db

# 4. Install Node packages
npm install

# 5. Create the database tables
npm run db:init

# 6. Add academic demo accounts
npm run db:seed

# 7. Start the website and API
npm start
```

Open **http://localhost:4000**.

If you already have PostgreSQL installed, update `DATABASE_URL` in `.env` and skip Docker Compose. Keep your real `.env` file private; do not commit it.

### Optional: run the app and database in Docker

```bash
docker compose up --build -d
docker compose exec web npm run db:seed
```

Then open **http://localhost:4000**. Stop the containers with `docker compose down`; add `-v` only if you intentionally want to delete the local database volume.

## Demo logins

All seeded demo accounts use the password **`CareSphere@123`**.

| Role | Login email | Purpose |
|---|---|---|
| Patient | `patient@caresphere.demo` | Book doctor and list medicine |
| Doctor | `doctor@caresphere.demo` | Confirm appointments, consult and clear medicine |
| NGO | `ngo@caresphere.demo` | Accept doctor-cleared medicine |
| Medical Store | `store@caresphere.demo` | Mark prescription as supplied |
| Recycling Outlet | `recycler@caresphere.demo` | Mark unsuitable medicine processed |
| Admin | `admin@caresphere.demo` | Verify new partner accounts |

The sign-in screen also has one-click demo account shortcuts.

## Test the main PPT workflow

1. Log in as **Patient**.
2. Open **Find a doctor**, choose a verified doctor and request an appointment.
3. Log in as **Doctor** in another browser profile (or log out and switch accounts). Open **Consultations**, confirm the appointment and open the consultation window.
4. Send a consultation message and save a prescription / professional instruction.
5. Switch back to **Patient** to see the consultation and prescription.
6. As Patient, open **My medicines** and submit an unused medicine with future expiry, sealed pack and storage as labelled.
7. As Doctor, open **Medicine clearance** and clear it for NGO matching (or reject it to send it to recycling).
8. As NGO, open **Approved medicines** and accept the matching record.
9. As Patient, open **My medicines** to view the donation history.
10. For the recycling path, submit an expired, recalled, damaged or poorly stored medicine. Log in as Recycling Outlet and mark it processed.
11. To test verification, sign up a new Doctor or partner account, then log in as Admin and verify it.
12. To test the Medical Store portal, issue a prescription as Doctor and mark it supplied as Medical Store.

## Project structure

```text
caresphere/
├── public/
│   ├── index.html       # Main HTML entry point
│   ├── styles.css       # Responsive modern UI and layout styles
│   └── app.js           # Frontend state, portal rendering, forms and API calls
├── server/
│   ├── index.js         # Express API routes and workflow rules
│   ├── auth.js          # JWT authentication and role access control
│   ├── db.js            # PostgreSQL connection and schema initialisation
│   ├── schema.sql       # Database tables and indexes
│   ├── init-db.js       # Creates database tables
│   └── seed.js          # Adds verified demonstration accounts
├── .env.example
├── docker-compose.yml
├── Dockerfile
├── .dockerignore
├── package.json
└── README.md
```

## Code walkthrough (where to look)

- `public/index.html`: loads the stylesheet and frontend JavaScript.
- `public/styles.css`: design tokens are at the top (`:root`); the responsive breakpoints are near the bottom.
- `public/app.js`:
  - `state`: current login, role, page and selected consultation.
  - `api()`: sends requests to the Express API and attaches the login token.
  - `topbar()`, `publicHome()`, `authPage()`: public home and authentication screens.
  - `navByRole`, `sidebar()`, `layout()`: role-based navigation and dashboard shell.
  - `patientDashboard()`, `doctorDashboard()`, `partnerDashboard()`, `adminDashboard()`: five stakeholder dashboards plus admin verification.
  - `doctorsPage()`, `appointmentsPage()`, `medicinesPage()`, `consultationPage()`: core workflow screens.
  - delegated click and submit handlers at the bottom: book appointment, send consultation messages, save prescription, clear medicine, accept donation and mark recycling.
- `server/index.js`:
  - authentication endpoints: `/api/auth/signup`, `/api/auth/login`, `/api/me`.
  - doctor discovery and appointments: `/api/doctors`, `/api/appointments`.
  - consultation messages and prescriptions: `/api/consultations` and `/api/prescriptions`.
  - medicine lifecycle: `/api/medicines` and its review/accept/recycle actions.
  - organisation matching: `/api/organisations`.
  - admin verification: `/api/admin`.
- `server/auth.js`: checks the JWT and ensures only the correct role can perform a workflow action.
- `server/schema.sql`: database design, including users, doctor profiles, organisation profiles, appointments, consultation messages, prescriptions, medicines and medicine history.

## Important prototype boundaries

These boundaries are intentional so the project does not claim features that are not actually connected:

- **No live SMS OTP or Google OAuth yet.** Sign-in currently accepts email or phone number plus password. Connect Firebase Authentication (phone OTP / Google) for production identity verification.
- **No live video calling.** The dedicated consultation page provides a persisted text-message workspace and prescription record. A video provider can be integrated later if required by the project.
- **No real payment gateway.** Consultation fee is displayed and stored with the appointment; no money is charged or transferred.
- **No deployed OCR / pill-recognition model.** The current prototype applies transparent rule-based risk flags. OCR, medicine image recognition, intelligent recommendations and ML risk models remain integration points in the PPT's AI/ML layer. A doctor remains responsible for clearance.
- **No external maps or push notifications.** NGO matching currently uses city as the location match and all status changes are persisted in the history. Maps and notification providers can be connected later.
- **Demo data is fictional.** The seeded doctor and organisations are test records, not real verified medical professionals or service providers.
- This is an academic demonstration, not a medical service. Medicine donation and disposal must follow applicable local laws and professional guidance.

## Security before any public deployment

Use a strong random `JWT_SECRET`, HTTPS, secure HttpOnly cookies, rate limits, email/phone verification, stricter input validation, database backups, encrypted file storage, privacy/consent policies, admin audit logs and a proper verification process. Do not deploy with the demo accounts or passwords enabled.
# care-sphere
