<div align="center">
  <img src="photos/logo.png.png" alt="Barangay Tugtug seal" width="140">

  # Barangay Tugtug E-System

  A web app for requesting barangay documents online and tracking them by reference number.
</div>

## About

Barangay Tugtug E-System is a web-based system for Barangay Tugtug, San Jose, Batangas. Residents can request clearances and certificates online, then check progress without visiting the Barangay Hall. Barangay staff manage those requests from one page instead of searching through paper records.

## Features

**Residents**

- Request a business clearance, barangay clearance, or certification (30 types)
- Receive a reference number for each request, such as `DOC-2026-1234`
- Track a request's status and the amount to pay
- Read about the barangay and its services

**Barangay staff**

- Log in with an email and password
- View document requests with totals for each status
- Search records, and filter them by status or date
- Update a request's status and record its release date
- Print the records page

Each document request moves through four statuses: **Pending → Processing → Ready → Released**.

## Project status

This project is still in development.

| Module | Status |
| --- | --- |
| Document requests and tracking | Implemented |
| Staff login form | Implemented; staff pages do not check the login session yet |
| Blotter reports | Form and page design only; reports are not saved yet |
| Dashboard | Calendar implemented; request summaries in progress |
| Contacts page | Not yet added |

Do not use it with real resident data until access control is complete.

## Built with

- HTML, CSS, and JavaScript
- PHP 8 or later, with PDO
- MySQL or MariaDB

## Getting started

### 1. Get the code

Install [XAMPP](https://www.apachefriends.org/) or another Apache, PHP, and MySQL setup. Then clone the project into your web root, which is `htdocs` in XAMPP:

```bash
git clone https://github.com/Matteo172/Barangay-E-System.git
```

### 2. Set up the database

Start Apache and MySQL, then create a database named `db_barangay_e-system`.

The repository does not include an SQL file yet, so the tables must be created by hand. The PHP code uses these tables and columns:

| Table | Columns |
| --- | --- |
| `users` | `id`, `email`, `password_hash`, `role`, `is_active` |
| `resident_information` | `resident_ID`, `first_name`, `last_name`, `middle_initial`, `sex`, `birthdate`, `birthplace` |
| `documents` | `document_ID`, `document_type`, `price` |
| `document_request` | `request_ID`, `document_refnumber`, `resident_ID`, `document_ID`, `contact`, `document_purpose`, `date`, `status`, `date_released`, `age`, `length_stay_years`, `length_stay_months`, `quantity` |
| `document_reference_number` | `document_refnumber`, `request_ID` |
| `blotter` | `blotter_ID`, `name`, `complainant_name`, `incident_date`, `status`, `complaint_details` |
| `blotter_reference_number` | `blotter_refnumber`, `blotter_ID` |

- `users.id`, `resident_ID`, and `request_ID` must be auto-incrementing primary keys.
- `documents` needs one row for each certificate, with IDs 1 to 30 matching the options in `residentform.html`.

### 3. Check the connection settings

The default settings are user `root` with no password on `localhost`. If yours differ, change the `DB_*` values at the top of each file in `php/`.

### 4. Add a staff account

There is no registration page. Generate a password hash:

```bash
php -r "echo password_hash('your-password', PASSWORD_DEFAULT);"
```

Then add a row to `users` with your email, that hash as `password_hash`, a role such as `staff`, and `is_active` set to `1`.

### 5. Open the app

Go to <http://localhost/Barangay-E-System/welcomepage.html>.

## Project structure

```text
Barangay-E-System/
├── *.html         Pages (start at welcomepage.html)
├── cssfile/       Stylesheet for each page
├── Javascript/    Page scripts
├── php/           Login, document request, and tracking endpoints
└── photos/        Logo, icons, and backgrounds
```
