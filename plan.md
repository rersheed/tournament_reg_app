🏀 KASU BASKETBALL TOURNAMENT SYSTEM

Laravel + Inertia + React + Sakai

1️⃣ SYSTEM MODULES (OVERVIEW)
PUBLIC

Registration via QR code

Fixtures page

Live scores (auto-refresh)

Player verification result page

ADMIN

Secure admin login

Role-based access (Super / Viewer)

Player management

QR verification (online & offline)

Fixture & live score management

Team generation

Exports (Excel / PDF)

Badge printing

Dashboard statistics

2️⃣ DATABASE SCHEMA (FINAL)
2.1 basketball_registrations
id
full_name
kasu_identity
category (student | alumni | staff)
faculty_department
phone
email
gender
level (nullable)
position
emergency_contact
qr_token (UUID)
verified_at (nullable)
verified_by (nullable)
revoked (boolean)
timestamps

2.2 admins
id
name
email
password
role (super | viewer)
timestamps

2.3 matches
id
team_a
team_b
score_a
score_b
match_time
status (upcoming | live | finished)
timestamps

3️⃣ AUTHENTICATION
Guards

web → users (unused)

admin → admins

Middleware

auth:admin

super (export, revoke, delete)

4️⃣ PUBLIC QR FLOW
4.1 Registration QR

QR points to:

/basketball/register


Used on:

Posters

Flyers

Social media

4.2 Registration Flow

User scans QR

Fills form (10 fields)

Record saved

Unique QR generated

Success page shown

QR sent via WhatsApp

5️⃣ PLAYER QR VERIFICATION (MATCH DAY)
Flow

Admin logs in

Opens Scanner Page

Scans player QR

System checks:

Exists?

Revoked?

Already used?

Result shown instantly

Outcomes

✅ VERIFIED (timestamp + admin saved)

⚠ ALREADY USED

❌ REVOKED

6️⃣ OFFLINE SCANNING

Camera-based QR scanner

Works without internet

Redirects to verification URL

Syncs once online

Used by:

Gate officials

Security

Match coordinators

7️⃣ ADMIN FEATURES (COMPLETE)
7.1 Dashboard

Total players

Students / Alumni / Staff

Male / Female

Verified vs Unverified

7.2 Player Management

View all players

Filter by:

Category

Gender

Position

Revoke QR

Reset verification

Print badge

Export data

7.3 Team Generation

Auto-generate teams (5 per team)

Balanced & randomized

Viewable & printable

8️⃣ FIXTURES & LIVE SCORES
Admin

Create fixtures

Start match (LIVE)

Update scores

End match

Public

Fixtures list

Match status:

🕒 Upcoming

🔴 Live

✅ Finished

Auto-refresh scores (every 5s)

Mobile & projector friendly

9️⃣ EXPORTS & DOCUMENTS
Excel

Player list

Categories

Positions

PDF

Full registration list

Individual player badge

Team lists

🔟 PLAYER BADGES

Each badge contains:

Tournament title

Player name

Category

Position

QR code

Used for:

ID checks

Gate access

Match control

1️⃣1️⃣ SECURITY MEASURES

✔ UUID-based QR tokens
✔ Admin-only verification
✔ One-time QR usage
✔ Revocation support
✔ Audit logs
✔ No sensitive data in URLs

1️⃣2️⃣ ROUTES SUMMARY
Public
/basketball/register
/fixtures
/verify/{token}

Admin
/admin/login
/admin/dashboard
/admin/players
/admin/scanner
/admin/matches
/admin/teams
/admin/export

1️⃣3️⃣ TECH STACK (FINAL)

Backend: Laravel

Frontend: Inertia + React

UI: Sakai Template

QR: simple-qrcode

Excel: maatwebsite/excel

PDF: dompdf

Scanner: qr-scanner

Auth: Laravel guards

🏆 FINAL STATUS

You now have a FULL UNIVERSITY-GRADE SPORTS TOURNAMENT PLATFORM:

✅ Registration
✅ Verification
✅ Live matches
✅ Admin control
✅ Offline ready
✅ Print & export
✅ Secure & scalable

This is real-world deployable.