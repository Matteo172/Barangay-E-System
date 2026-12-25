<div align="center">
  <img src="photos/logo.png.png" alt="Barangay Tugtug seal" width="140">

  # Barangay Tugtug E-System

  A web app for requesting barangay documents, filing blotter reports, and tracking both by reference number.
</div>

## About

Barangay Tugtug E-System is a web-based system for Barangay Tugtug, San Jose, Batangas. Residents can request documents and file blotter reports online, then check progress without visiting the Barangay Hall. Barangay staff manage requests, hearings, and case records in one place instead of searching through paper files.

> The latest version is on the [`Final-Touch`](https://github.com/Matteo172/Barangay-E-System/tree/Final-Touch) branch. This README describes that version.

## Features

**Residents**

- Request a business clearance, barangay clearance, or certification (30 types)
- File a blotter report
- Receive a reference number, such as `DOC-2026-1234` for documents or `BRGY-2026-1234` for blotters
- Track a request's status, the amount to pay, and any blotter hearing schedules

**Barangay staff**

- Log in with an email and password
- See the latest requests and a calendar of upcoming hearings on the dashboard
- Search records, and filter them by status or date
- Update document requests and record their release dates
- Schedule up to three hearings for each blotter case and record the outcomes
- Print document and blotter records
- View charts of document requests by type and blotter cases by month

**Request statuses**

- Documents: Pending → Processing → Ready → Released
- Blotters: Pending → Scheduled → Resolved or Escalated

A blotter case is escalated automatically if the third hearing ends without a resolution.

## Project status

This project is still in development. These parts are not finished:

- Staff pages do not check the login session yet. Do not use the system with real resident data until they do.
- The Contacts page has not been added.
- `Hearings.html` is empty. The **Hearings** button on the Blotter page lists scheduled cases instead.

## Built with

- HTML, CSS, and JavaScript
- PHP 8 or later, with PDO
- MySQL or MariaDB
- [Chart.js](https://www.chartjs.org/), loaded from a CDN, for the analytics charts

## Getting started

### 1. Get the code

Install [XAMPP](https://www.apachefriends.org/) or another Apache, PHP, and MySQL setup. Then clone the project into your web root, which is `htdocs` in XAMPP:

```bash
git clone -b Final-Touch https://github.com/Matteo172/Barangay-E-System.git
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
| `blotter` | `blotter_id`, `reference_number`, `full_name`, `age`, `civil_status`, `address`, `occupation`, `petsa` (incident date), `oras` (incident time), `complaint_against`, `complaint_type`, `complaint_details`, `submitted_at`, `status` |
| `blotter_details` | `detail_id`, `blotter_refnumber`, `blotter_id`, `resolution_notes`, `resolved_at`, `presiding_kagawad`, `secretary_name`, `created_at`, `updated_at`, plus the hearing columns below |
| `blotter_reference_number` | `blotter_refnumber`, `detail_id` |

- `blotter_details` also needs `schedule_date_N`, `schedule_time_N`, `schedule_details_N`, and `schedule_outcome_N`, where `N` is 1, 2, and 3.
- `users.id`, `resident_ID`, `request_ID`, `blotter_id`, and `detail_id` must be auto-incrementing primary keys.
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

On Linux, file names are case-sensitive. Rename `Javascript/blotter.js` to `Blotter.js` and `photos/Home.png` to `home.png`, or the Blotter page and the Home icon will not load.

## Project structure

```text
Barangay-E-System/
├── *.html         Pages (start at welcomepage.html)
├── cssfile/       Stylesheet for each page
├── Javascript/    Page scripts
├── php/           Login, document, blotter, analytics, and tracking endpoints
└── photos/        Logo, icons, and backgrounds
```
