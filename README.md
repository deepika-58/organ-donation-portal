# LifeBridge — Organ Donation Registration Portal

A full-stack **Django**, **HTML**, **CSS**, and **SQLite** web application built for the **Organ Donation Registration** practical examination.

---

## 1. Purpose & Overview

**LifeBridge** enables citizens to register as organ donors, select preferred accredited hospitals, download/print a digital Organ Donor Pledge Card, and submit or track hospital organ requests—while giving Administrators (Medical Coordinators) full oversight to verify pledges, manage donation centers, coordinate organ requests, and assign user roles.

---

## 2. Django Project Structure

The project is organized into a central project configuration and two dedicated Django applications:

- `organ_donation_portal/` — Main Django project configuration (`settings.py`, `urls.py`, `wsgi.py`)
- `accounts/` — User authentication, registration, login/logout, profile management, and role-based access control (`UserProfile`, `@admin_required` decorator, role context processor)
- `registry/` — Core Organ Donation models (`DonationCenter`, `OrganDonor`, `OrganRequest`), validation forms, CRUD views, search & filtering, pagination, dashboard analytics, and `seed_data` management command
- `templates/` — Reusable layout (`base.html`), partials (`_navbar.html`, `_messages.html`, `_pagination.html`), custom `403.html` / `404.html`, and app-specific templates
- `static/css/style.css` — Responsive custom CSS stylesheet (including print styling for Digital Donor Cards)
- `db.sqlite3` — Pre-migrated and seeded SQLite database

---

## 3. Database Models & Relationships

1. **`UserProfile`** (`accounts.models`)
   - `OneToOneField` -> Django `User`
   - Stores `role` (`user` or `admin`), `phone`, `city`
2. **`DonationCenter`** (`registry.models`)
   - Accredited hospitals/centers (`name`, `city`, `state`, `address`, `contact_phone`, `email`, `is_active`)
3. **`OrganDonor`** (`registry.models`)
   - `ForeignKey` -> `User` (account owner)
   - `ForeignKey` -> `DonationCenter` (`preferred_center`)
   - `ForeignKey` -> `User` (`verified_by`)
   - Auto-generated unique `donor_card_id` (`ODR-YYYY-XXXXXX`), `full_name`, `date_of_birth`, `gender`, `blood_group`, `organ_type`, `emergency_contact_name`, `emergency_contact_phone`, `consent_given`, `status` (`Pending`, `Verified`, `Active`, `Inactive`)
4. **`OrganRequest`** (`registry.models`)
   - `ForeignKey` -> `User` (`requested_by`)
   - `ForeignKey` -> `DonationCenter` (`hospital_center`)
   - `patient_name`, `blood_group`, `organ_needed`, `urgency`, `clinical_notes`, `status`

---

## 4. Key Features & Role-Based Access Control (RBAC)

| Feature / Route | Guest | User (Donor) | Admin (Coordinator) |
| --- | --- | --- | --- |
| Home Dashboard & Live Statistics (`/`) | Allowed | Allowed | Allowed |
| Active Donation Centers Directory (`/centers/`) | View / Search | View / Search | Full CRUD |
| Register / Login / Logout (`/accounts/...`) | Allowed | Allowed | Allowed |
| Personal / Admin Dashboard (`/dashboard/`) | Login Redirect | Own Pledges & Requests | Full System Metrics |
| Search & Filter Donor Registry (`/donors/`) | Login Redirect | Verified Directory + Own | All Donors + Actions |
| Pledge Organs (`/donors/add/`) | Login Redirect | Allowed | Allowed |
| View Donor Card (`/donors/<id>/`) | Login Redirect | Own Records Only (403 otherwise) | All Records |
| Edit Donor Record (`/donors/<id>/edit/`) | Login Redirect | Own Pending Only (403 otherwise) | All Records & Status |
| Delete Donor / Center / Request (`.../delete/`) | Login Redirect | **403 Access Denied** | Allowed |
| Admin Console & User Roles (`/admin-panel/`, `/accounts/users/`) | Login Redirect | **403 Access Denied** | Allowed |

---

## 5. Setup & Run Instructions

1. **Navigate to the project folder:**
   ```bash
   cd organ_donation_portal
   ```
2. **Install dependencies (Django 5.2+):**
   ```bash
   pip install -r requirements.txt
   ```
3. **Apply database migrations:**
   ```bash
   python manage.py migrate
   ```
4. **Seed sample data (optional if using included `db.sqlite3`):**
   ```bash
   python manage.py seed_data
   ```
5. **Run the development server:**
   ```bash
   python manage.py runserver
   ```
6. **Open in browser:**
   `http://127.0.0.1:8000/`

---

## 6. Demo Examiner Credentials

- **Administrator (`Admin` role):**
  - Username: `admin`
  - Password: `Admin@123`
- **Standard User (`User` role):**
  - Username: `donor_user`
  - Password: `User@123`

---

## 7. Running Automated Tests

```bash
python manage.py test
```

---

## 8. Individual Examination Modification Note

*(Update this section during the practical examination to document the exact individual modification task completed, affected files, and verification steps.)*
