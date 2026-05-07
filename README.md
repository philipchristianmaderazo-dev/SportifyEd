# SportifyEd Thesis System

'db_pass' => 'YourStrongPass123!'

Hybrid web and mobile system for:
- Gym reservation
- Intramural sports event scoring

Both systems are separate in UI/workflow, but share one database and authentication.

## Stack

- Backend API: PHP (recommended: Laravel 11 for fast RBAC/API development)
- Web: React + Vite
- Mobile: React Native + Expo
- Database: MySQL (`SPORTIFYEDfinalDB`)

## Project Structure (recommended)

```text
SportifyEd/
  backend-api/                # PHP API (JWT auth, RBAC, business logic)
  web-app/                    # React web app
  mobile-app/                 # Expo React Native app
  database/
    sportifyed_schema.sql
```

## Build Order (your requested sequence)

1. Web: landing page + login + super admin
2. Web: gym reservation module
3. Web: intramural scoring module
4. Mobile: gym reservation module
5. Mobile: intramural scoring module

## Core Rules

- One login page for all roles
- Redirect user by role after login
- Same API + DB for web and mobile
- Same functionality across web and app, but UI can differ
- Super Admin is web-only

## Next implementation tasks

1. Create PHP API with:
   - JWT login/logout
   - Role middleware (`SUPER_ADMIN`, `ADMIN_RESERVATION`, `ADMIN_SCORING`, `COMMITTEE`, `STUDENT`, `AGENT`)
   - CRUD endpoints per module
2. Create React web app:
   - Public routes: landing, login
   - Protected routes by role
3. Add reservation workflow:
   - Agent submit -> Admin Reservation approve/reject -> notifications/logs
4. Add scoring workflow:
   - Admin Scoring creates event/sport/match -> Committee records live score -> submit final -> ranking auto tally
5. Create Expo app with same module features (except Super Admin)

## Database

Use this file to initialize DB:
- `database/sportifyed_schema.sql`

Seed initial super admin:
- `backend-api/sql/seed_super_admin.sql`

## Step 1 Implemented

- Backend API scaffold in `backend-api`
  - Login/logout/me endpoints
  - Super admin dashboard endpoint
  - Super admin user management endpoints (list/create/update/delete)
  - Announcement endpoints (list/create)
  - Basic role guard and system logs
- Web app scaffold in `web-app`
  - Landing page
  - Login page
  - Protected super admin dashboard
  - Super admin cards, create user form, create announcement form, user list/search

## Run Locally

1. Setup DB
   - Import `database/sportifyed_schema.sql`
   - Import `backend-api/sql/seed_super_admin.sql`
2. Configure backend
   - Copy `backend-api/config/env.example.php` to `backend-api/config/env.php`
   - Adjust DB credentials if needed
3. Start PHP backend
   - From `backend-api/public`: `php -S localhost:8000`
4. Start web app
   - From `web-app`: `npm install`
   - Run: `npm run dev`
5. Login
   - Username: `superadmin`
   - Password: `Admin@123`

## Mobile App (Step 4)

- Expo app scaffold is in `mobile-app`
- Includes role flows for:
  - `ADMIN_RESERVATION` (dashboard, manage facilities/equipment, approve/reject)
  - `AGENT` (dashboard, reserve form, calendar/history)

Run:
1. `cd mobile-app`
2. `npm install`
3. `npm start`

Important:
- Start backend for LAN: `php -S 0.0.0.0:8000` (not `localhost` only).
- In the app login screen, set **API base** to `http://YOUR_LAN_IP:8000/api`.
- If you still see **Network request failed** on Android while the phone browser works, the OS is often blocking cleartext HTTP for the app. Use **ngrok** (or similar): `ngrok http 8000`, then set API base to `https://YOUR_SUBDOMAIN.ngrok-free.app/api`.
- `app.json` sets `android.usesCleartextTraffic` and iOS ATS exceptions; **Expo Go** may still enforce stricter rules — a **development build** (`expo run:android`) applies your `app.json` fully.

# SportifyEd
