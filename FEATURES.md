# thrumble.college — Complete Feature Guide

> **Platform:** Higher-Education & College ERP Management System  
> **Brand:** **Thrumble** (`thrumble.college`)  
> **Target Segment:** Indian Colleges, Autonomous Institutions, Polytechnic/Diploma Institutes & Multi-College University Groups (NEP 2020, CBCS, NAAC, NIRF & AISHE Aligned)  

---

## 1. Executive Overview

**thrumble.college** is an end-to-end Higher-Education Enterprise Resource Planning (ERP) and Campus Management platform engineered specifically for Indian colleges and university groups under the **Thrumble** banner. Built on **Laravel 13**, it unifies 30 operational, academic, financial, residential, and statutory compliance modules behind a single authenticated portal.

### Ideal Target Business in India
- **Engineering, Arts, Science & Commerce Colleges** (UG, PG, Diploma, and Certificate programmes)
- **Autonomous & Affiliated Institutions** operating under **NEP 2020** and **Choice Based Credit System (CBCS)**
- **Multi-Campus / Multi-College Educational Trusts & University Groups** requiring centralized AISHE/NAAC/NIRF tracking and consolidated governance

### Core Value Proposition
- **Lead-to-Alumni Lifecycle:** Connects enquiry CRM, online admissions with automated merit/waiting lists, student 360° SIS, NEP/CBCS academics, attendance, exams & SGPA transcripts, fee collection, placements, scholarships, digital certificates, and alumni relations in one relational schema.
- **Indian Statutory & Payroll Readiness:** Built-in INR (`₹`) currency formatting, Indian reservation categories (`General`, `OBC`, `SC`, `ST`, `EWS`), optional 12-digit Aadhaar capture with consent, Indian payroll deductions (`PF`, `ESI`, `Professional Tax`, `TDS`), GST/TDS voucher fields, Vendor `GSTIN`/`PAN`, and `NAAC`/`NIRF`/`AISHE`/`UGC`/`AICTE`/`NBA`/`IQAC` compliance tracking.
- **Dedicated Role Portals:** Tailored self-service experiences for **Super Administrators**, **Faculty**, **Students**, **Parents/Guardians**, **Accountants**, and **Librarians**.

### Quick Codebase Metrics

| Metric | Verified Count / Value |
|---|---|
| **Functional Modules** | **30** (spanning 15 domain controllers + authentication) |
| **Eloquent Models** | **74** domain models (+ `User`, extending `BaseModel` — 75 model files) |
| **Database Tables** | **82** tables across **9** migration files (74 ERP domain tables + 8 Laravel core tables) |
| **Web Routes** | **108** routes in `routes/web.php` (+ `/up` health check = **109** total routes) |
| **REST API Routes** | **0** (`routes/api.php` is not configured; web session + Blade architecture) |
| **User Roles** | **6** roles (`super_admin`, `faculty`, `student`, `parent`, `accountant`, `librarian`) + **16** permission slugs |
| **Tech Stack** | Laravel `^13.17`, PHP `^8.3`, Blade, Tailwind CSS, Chart.js, SQLite / MySQL-ready |

---

## 2. Technology Stack & Architecture

Verified directly from [composer.json](file:///home/hexpit/thrumble/college/composer.json), [package.json](file:///home/hexpit/thrumble/college/package.json), [bootstrap/app.php](file:///home/hexpit/thrumble/college/bootstrap/app.php), and [resources/views/layouts/app.blade.php](file:///home/hexpit/thrumble/college/resources/views/layouts/app.blade.php):

| Layer | Technology / Package | Notes from Codebase |
|---|---|---|
| **Backend Framework** | **Laravel `^13.17`** (`laravel/framework`) on **PHP `^8.3`** | Uses Laravel 13 streamlined `Application::configure()` bootstrap with `laravel/tinker` `^3.0` |
| **Architecture Pattern** | **MVC (Controllers + Eloquent + Blade)** | 16 controllers (`app/Http/Controllers/`), 74 domain models inheriting `BaseModel` (`$guarded = ['id']`), 40 Blade views (`resources/views/`) |
| **Frontend Styling & JS** | **Blade Templates + Tailwind CSS + Chart.js** | Layouts load Tailwind CSS (`cdn.tailwindcss.com`) and Chart.js (`cdn.jsdelivr.net/npm/chart.js`); `package.json` also includes `@tailwindcss/vite` `^4.0.0`, `tailwindcss` `^4.0.0`, `vite` `^8.0.0`, `laravel-vite-plugin` `^3.1` |
| **Auth & RBAC** | **Laravel Session Auth + Custom `EnsureRole` Middleware** | `auth` middleware across all ERP routes; `role` middleware alias (`App\Http\Middleware\EnsureRole`) checking active user status and role slugs; `Role` & `Permission` models with `role_permission` pivot |
| **Document Printing & Exports** | **Native Browser Print (`window.print()`) + PHP `fputcsv` + JSON** | Print-optimized Blade views (`@media print` `.no-print` / `.print-full`) for ID cards, admit cards, marksheets, receipts, payslips, and certificates; no third-party PDF/Excel composer packages installed |
| **Database / Queue / Cache** | **SQLite (default `.env.example`) / MySQL-compatible** | `SESSION_DRIVER=database`, `QUEUE_CONNECTION=database`, `CACHE_STORE=database`, `FILESYSTEM_DISK=local` |
| **Testing & Dev Tooling** | **PHPUnit `^12.5.12`**, `mockery/mockery`, `fakerphp/faker`, `laravel/pint`, `laravel/pail` | Feature test suite in `tests/Feature/CollegeErpModulesTest.php` covering auth, RBAC, route rendering, print views, and core E2E workflows |

---

## 3. User Roles & Access Control

Authentication is enforced via Laravel session auth (`AuthController`) with status validation (`status === 'Active'`) and audit logging (`LOGIN` / `LOGOUT` with IP address). Route-level authorization is enforced by `EnsureRole` (`role:...`), where `super_admin` bypasses all role checks and inactive users receive HTTP `403`.

### Seeded Roles & Capabilities

| Role Slug | Display Name | Home Redirect on Login | Accessible Modules & Routes |
|---|---|---|---|
| `super_admin` | **Super Administrator** | `/dashboard` | Full access to all 30 modules, all portals, and System & RBAC settings |
| `faculty` | **Faculty / Professor** | `/portal/faculty` | Faculty Portal (timetable, leave application), Class & Timetable, Student/Staff Attendance & Shortage Alerts, Examinations & Marks Entry, LMS & Grading, Library Catalogue & Circulation |
| `student` | **Student** | `/portal/student` | Student Self-Service Portal (attendance %, fee balance, timetable, LMS assignment submission, library issues, announcements) + printable ID Card, Marksheet, Fee Receipt, Admit Card, Certificate views |
| `parent` | **Parent / Guardian** | `/portal/parent` | Parent/Guardian Portal with multi-child switcher (`student_guardians.parent_user_id`), attendance status, fee balance, exam results, announcements |
| `accountant` | **Finance & Accounts** | `/dashboard` *(note: `/dashboard` requires `super_admin`; direct routes below work)* | Student Fees & Fee Structures (`/fees`), College Finance & Vouchers (`/finance`), Procurement & Inventory (`/procurement`), Payroll Processing & Payslips (`/payroll`) |
| `librarian` | **Librarian** | `/dashboard` *(direct `/library` route accessible)* | Library Catalogue, Book Creation, Issue, Return (with fine calculation), and Renewal (`/library`) |

### Permission Matrix Schema
- `permissions` table stores 16 module-level slugs (`manage.admissions`, `manage.students`, `manage.academics`, `manage.attendance`, `manage.exams`, `manage.library`, `manage.fees`, `manage.finance`, `manage.hr`, `manage.payroll`, `manage.hostel`, `manage.transport`, `manage.lms`, `manage.placement`, `manage.compliance`, `manage.settings`), linked to `roles` via `role_permission` and exposed via `User::hasPermission(string $slug)`.

---

## 4. Detailed Module-by-Module Feature Breakdown

### 4.1 Executive Dashboard & Analytics (`DashboardController`)
- **Live KPI Cards:** Active enrolled students, teaching faculty vs. non-teaching staff count, admission enquiry count & conversion rate (`Converted / Total * 100`), online applications received & pending verification (`Submitted`, `Waiting List`), today's campus attendance percentage (defaults to `92.4%` if no records exist for today), pending fee accounts & total outstanding fee balance (`₹`), library books issued/overdue/total copies, placement drives & selected students, total institutional income (`Receipt` vouchers + `Completed` fee payments), and total expenses (`Payment` vouchers).
- **Interactive Charts (Chart.js):**
  - Course-wise student enrollment bar chart.
  - Revenue vs. Expense vs. Outstanding Fees doughnut chart.
  - Academic Grade distribution pie chart (`ExamMark` grouped by `grade`).
- **Operational Feeds:** Top 5 upcoming examinations (`end_date >= today`) and latest 4 institutional announcements.

### 4.2 Online Admission Management (`AdmissionController`)
- **Application Submission Form (`/apply`):** Captures programme (`Course`), academic session, applicant personal details, gender, Indian reservation category (`General`, `OBC`, `SC`, `ST`, `EWS`), optional 12-digit Aadhaar number with explicit consent checkbox (`aadhaar_consent`), parent names, Class 10 & Class 12 board/percentage, entrance exam name & score, permanent address, and file uploads for passport photo and signature (`max:2048` KB, stored on `public` disk).
- **Automated Calculations & References:**
  - Auto-generates `application_no` (`APP-YYYY-XXXX`), weighted `merit_score = (class_12_percentage * 0.5) + (entrance_score * 0.5)` (falling back to Class 12 % if entrance score is omitted), and simulated application fee payment reference (`UPI-...`, `₹500.00` default).
  - Logs a WhatsApp confirmation entry in `notification_logs`.
- **Application Status Tracker (`/track-application`):** Lookup by `application_no` showing programme, category, merit score, merit rank, fee payment status, transaction ID, and registration number.
- **Merit & Waiting List Engine (`generateMeritList`):** Ranks `Submitted`, `Verified`, and `Waiting List` applications descending by `merit_score`, assigns `merit_rank`, and classifies applicants as `Merit Listed` if `merit_score >= course.cutoff_percentage` else `Waiting List`.
- **Status Lifecycle & Auto-Admission Conversion (`updateStatus`):**
  - Statuses: `Submitted` → `Verified` / `Merit Listed` / `Waiting List` / `Approved` / `Confirmed` / `Rejected` / `Cancelled`.
  - When marked **`Confirmed`**: automatically generates `registration_number` (`REG-YYYY-XXXX`), creates a `User` login (`student` role, default password `password`), creates a `Student` SIS record (`VV<YY><COURSE><ID>`, `ADM-YYYY-XXXX`, last 4 Aadhaar digits), and provisions a `StudentFeeAccount` from the course's `FeeStructure` (falling back to `₹55,000` if no structure exists) with a 30-day due date.
  - When marked **`Cancelled`**: records `refund_amount = application_fee_amount`.
  - Logs an Email status-update entry in `notification_logs`.
- **Printable Admission Receipt (`/admissions/{application}/receipt`):** Print-ready fee & application receipt.

### 4.3 Enquiry & Admission CRM (`AdmissionController`)
- **Lead Registration (`/enquiries`):** Generates `ENQ-YYYY-XXX` from sources (`Walk-in`, `Telephone`, `Online`, `Campaign`, `Referral`), with campaign name, course interest, assigned counsellor (`super_admin` or `faculty` users), next follow-up date, and notes.
- **Follow-up & Conversion Lifecycle:** Logs timestamped `EnquiryFollowup` entries per counsellor with outcome, updates `next_followup_date`, tracks `lost_reason`, and transitions statuses (`New` → `Follow-up` → `Converted` / `Lost`).
- **Bulk Lead Communication:** Dispatches bulk `WhatsApp`, `SMS`, or `Email` messages to all active (`New`, `Follow-up`) leads and records entries in `notification_logs`.

### 4.4 Student Information System — SIS (`StudentController`)
- **Student Directory & Search (`/students`):** Filter and search by name, `unique_student_id`, `admission_number`, course, or status (`Active`, `Passed Out`, `Suspended`, `Withdrawn`).
- **Direct Student Enrollment:** Enrolls students with auto-generated `unique_student_id` (`VV<YY>ST<SEQ>`), `admission_number`, `registration_number`, `roll_number`, student `User` login, and optional primary `StudentGuardian` (`Father`).
- **360° Student Profile (`/students/{student}`):** Consolidates personal/academic demographics, guardian contacts, document repository with upload & verification (`is_verified = true`, `max:5120` KB), fee ledger balances, issued certificates, exam marks, and status/semester/migration history updates (`transfer_migration_notes`).
- **Printable Digital Student ID Card (`/students/{student}/id-card`):** Formatted ID card showing college/campus header, student initials badge, unique ID, admission & registration numbers, department, blood group, emergency phone, and session validity footer.

### 4.5 Course & Academic Management — NEP 2020 / CBCS (`AcademicController`)
- **Departments & Programmes (`/academics`):** Manages departments (`college_id`, unique `code`, `hod_name`) and academic programmes across `Undergraduate`, `Postgraduate`, `Diploma`, and `Certificate` levels with duration, total semesters, total credits, intake capacity, cut-off percentage, and toggles for **NEP 2020** (`nep_2020_enabled`) and **CBCS** (`cbcs_enabled`).
- **Curriculum & Subject Types:** Supports NEP/CBCS subject classifications (`Core`, `Elective`, `Practical`, `AECC`, `SEC`, `GE`, `Project`) with credit weightage, `max_internal_marks`, `max_external_marks`, semester mapping, and syllabus summaries.
- **Academic Calendar:** Session-linked calendar supporting `Academic`, `Holiday`, `Examination`, `Cultural`, and `Workshop` events with start/end dates.

### 4.6 Class Sections & Timetable Management (`AcademicController`)
- **Class Sections (`/timetable`):** Maps `course_id`, `semester`, `section_name`, `room_no`, and `class_teacher_id` (`Employee`).
- **Slot Scheduling with Automated Conflict Detection:** Schedules `Lecture`, `Practical`, `Lab`, and `Special` slots across `Monday`–`Saturday`, with optional `substitute_faculty_id`.
- **Conflict Guard:** Rejects overlapping time ranges (`existing.start_time < new.end_time AND existing.end_time > new.start_time`) on the same `day_of_week` if the same **Faculty**, **Room**, or **Class Section** is already booked.

### 4.7 Attendance Management (`AttendanceController`)
- **Multi-Mode Student Attendance (`/attendance`):** Batch attendance entry by date, subject, and optional class section supporting `Manual`, `QR`, `Biometric`, and `RFID` recording methods and `Present`, `Absent`, `Late`, `Excused` statuses (`updateOrCreate` per student/subject/date).
- **Faculty & Staff Attendance:** Daily check-in/check-out logging via `Manual`, `Biometric`, or `RFID` with `Present`, `Absent`, `Late`, `Half Day`, and `On Leave` statuses.
- **Automated `<75%` Attendance Shortage Calculation & Alerts:** Calculates `(Present + Late) / Total * 100` per active student, flags students below `75.0%`, and triggers one-click SMS shortage alerts to the student's primary guardian (or student fallback) logged in `notification_logs`.
- **Attendance Correction Workflow:** Supports approving/rejecting `AttendanceCorrection` requests (`Pending` → `Approved` / `Rejected`).

### 4.8 Examination Management & SGPA/CGPA (`ExaminationController`)
- **Exam Creation (`/exams`):** Supports `Internal`, `Mid-Semester`, `End-Semester`, `Practical`, `Supplementary`, and `Backlog` exams linked to academic session, course, and semester, with result publication toggle (`is_published`).
- **Exam Scheduling & Invigilation:** Assigns exam date, time window, room/hall, invigilator (`Employee`), `max_marks`, `passing_marks`, and `question_paper_code`.
- **Marks Entry & Auto-Grading Engine (`storeMark`):** Validates internal (`0–50`) and external (`0–100`) marks, sums `total_marks`, and automatically computes 10-point CBCS grades, grade points, and `Pass`/`Backlog` status:
  - `90+`: **O** (10.0 GP) | `80–89.99`: **A+** (9.0 GP) | `70–79.99`: **A** (8.0 GP) | `60–69.99`: **B+** (7.0 GP) | `50–59.99`: **B** (6.0 GP) | `40–49.99`: **C** (5.0 GP) | `<40`: **F** (0.0 GP, `Backlog`).
- **Admit Cards & Marksheets:**
  - **Admit Card (`/exams/{exam}/admit-card/{student}`):** Auto-provisions `ExamRegistration` with `seat_no` and `admit_card_number` and displays exam schedule table for printing.
  - **Statement of Marks (`/students/{student}/marksheet`):** Computes total credits earned and weighted SGPA (`sum(credits * grade_point) / sum(credits)`).

### 4.9 Library Management (`LibraryController`)
- **Catalogue & Search (`/library`):** Manages `Regular`, `Reference`, `Journal`, `Magazine`, and `E-Book` items with `accession_no`, `isbn`, auto-generated barcode tag (`LIBxxxxx`), `rack_location`, `ebook_url`, and available/total copy tracking; searchable by title, author, or ISBN.
- **Circulation (Issue / Return / Renew):**
  - Issues books to `Student` or `Faculty` users (`due_days` 1–90), validating `available_copies >= 1` and decrementing stock.
  - **Renew:** Extends `due_date` by +14 days and sets status to `Issued`.
  - **Return & Overdue Fine Calculation:** Computes overdue days (`today > due_date`) at **`₹5` per day**, marks `fine_paid` if fine > 0, sets status `Returned`, and increments `available_copies`.

### 4.10 Fee & Student Accounts (`FeeFinanceController`)
- **Fee Structures (`/fees`):** Configures course-, semester-, and reservation-category-wise (`All`, `General`, `OBC`, `SC`, `ST`, `EWS`) fee heads (`admission_fee`, `tuition_fee`, `exam_fee`, `library_fee`, `lab_fee`, `hostel_fee`, `transport_fee`, `misc_fee`) with auto-calculated `total_fee`.
- **Student Fee Ledger & Payment Collection:** Tracks `total_amount`, `concession_amount`, `scholarship_amount`, `late_penalty`, `paid_amount`, `balance_amount`, and status (`Pending`, `Partial`, `Paid`). Supports partial or full fee collection via `UPI`, `Card`, `NetBanking`, `Cash`, `Cheque`, or `DD`, generating unique `RCPT-YYYY-XXXX` receipt numbers and updating account balances.
- **Printable Fee Receipt (`/fees/payments/{payment}/receipt`):** Displays receipt number, payment date, student details, payment mode, transaction reference, amount paid, and remaining balance.

### 4.11 College Finance & Accounting (`FeeFinanceController`)
- **Chart of Accounts & General Ledger (`/finance`):** Categorizes accounts across `Asset`, `Liability`, `Equity`, `Income`, and `Expense`, summarizing total ledger Income, Expenses, and Assets.
- **Financial Vouchers:** Records `Payment`, `Receipt`, `Contra`, and `Journal` vouchers (`VCH-YYYY-XXX`) with debit/credit account selection (enforced `different:debit_account_id`), `amount`, **`gst_amount`**, **`tds_amount`**, optional department allocation, and narration.
- **Department Budgets & Fixed Assets:** Displays FY-wise department `allocated_amount` vs. `utilized_amount` and fixed asset registers with `purchase_cost`, `depreciation_rate`, and `current_value`.

### 4.12 Faculty & Staff HR (`HrPayrollController`)
- **Employee Directory & Onboarding (`/hr`):** Registers `Faculty`, `Non-Teaching`, and `Admin` staff with auto-generated `staff_id` (`FAC-XXX` / `STF-XXX`), linked `User` account (`faculty` or `super_admin` role), qualification, experience, joining date, weekly workload hours, and Indian statutory identifiers (`pan_number`, `uan_number`, `esi_number`, `bank_account_no`, `ifsc_code`).
- **Auto-Provisioned Salary Structure:** Creating an employee automatically initializes `SalaryStructure` with `HRA = 20%` of Basic, `DA = 15%` of Basic, `TA = ₹3,200`, PF & PT enabled, and default monthly TDS (`₹3,500` if Basic > `₹60,000`, else `₹800`).
- **Leave Management & Evaluations:** Reviews `Casual`, `Medical`, `Earned`, `Maternity`, `Duty`, and `LWP` leave applications (`Pending` → `Approved` / `Rejected` with `approved_by` tracking) and displays `EmployeeEvaluation` performance records.

### 4.13 Payroll Management (`HrPayrollController`)
- **Monthly Payroll Engine (`/payroll`):** Batch-processes monthly payroll for all `Active` employees with a `SalaryStructure`, computing:
  - `Gross Salary = Basic + HRA + DA + TA + Special Allowance`
  - `PF = 12% of Basic` (if `pf_enabled`)
  - `ESI = 0.75% of Gross` (if `esi_enabled`)
  - `Professional Tax = ₹200` (if `pt_enabled`)
  - `TDS = salary_structures.tds_monthly`
  - `Net Salary = Gross - (PF + ESI + PT + TDS)`
  - Auto-generates `bank_ref` (`NEFT-<YYYY><MM>-<emp_id>`) and marks status `Paid`.
- **Printable Salary Payslip (`/payroll/{payroll}/payslip`):** Displays employee metadata, UAN/PAN, NEFT reference, earnings breakdown, statutory deductions (PF, ESI, PT, TDS), and Net Salary credited.

### 4.14 Hostel Management (`FacilityLmsController`)
- **Hostel & Room Allocation (`/hostel`):** Manages `Boys`, `Girls`, and `Co-Ed` hostels with warden assignment, monthly hostel & mess fees, and room types (`Single`, `Double`, `Triple`, `Dormitory`). Allocates beds to students while preventing over-allocation (`occupied_beds >= capacity`) and incrementing occupancy.
- **Hostel Activity Register:** Logs `Visitor`, `Complaint`, `Maintenance`, `Outing Request`, and `Attendance` entries linked to hostels and students.

### 4.15 Transport Management (`FacilityLmsController`)
- **Fleet, Routes & Allocations (`/transport`):** Displays vehicles (`Bus`, `Mini Bus`, `Van`) with driver details, license, insurance/fitness expiry fields, `gps_device_id`, and `last_fuel_liters`; routes with ordered `stops_json` and monthly fee; and allocates students to routes and pickup stops.

### 4.16 Procurement & Inventory (`FeeFinanceController`)
- **Purchase Requisitions & Orders (`/procurement`):** Departments submit `PurchaseRequisition` (`PR-YYYY-XXX`) items with quantity and estimated cost; accounts/admin issue `PurchaseOrder` (`PO-YYYY-XXX`) against `Vendor` records (storing `gstin` and `pan`), automatically updating linked requisition status to `PO Created`.
- **Department Stock Inventory:** Tracks `InventoryItem` records across `Lab Equipment`, `Furniture`, `Stationery`, `IT Hardware`, and `Sports` with stock quantities, units, reorder levels, and condition statuses.

### 4.17 Student Self-Service Portal (`PortalController`)
- **Dashboard (`/portal/student`):** Shows student ID, course/semester, live attendance percentage (highlighted red below 75%), total fee balance, weekly timetable for the student's class section, library borrowed books, fee payment receipt print links, ID card & marksheet shortcuts, announcements targeted to `All`/`Students`, and inline **LMS Assignment Submission** (`submission_url` + notes).

### 4.18 Faculty Self-Service Portal (`PortalController`)
- **Dashboard (`/portal/faculty`):** Displays Staff ID, designation, department, assigned subject count, weekly workload hours, personal teaching timetable, quick navigation buttons to Attendance / Marks Entry / LMS, faculty-targeted announcements, and **Leave Application** form (auto-calculating inclusive `days` between `from_date` and `to_date`) with status history.

### 4.19 Parent / Guardian Portal (`PortalController`)
- **Dashboard (`/portal/parent`):** Supports **multi-child switching** via `student_guardians.parent_user_id` (`?student_id=...`), displaying the selected ward's course/semester, attendance percentage (`<75%` warning), outstanding fee balance, exam marks/grades, and `All`/`Parents`/`Students` announcements.

### 4.20 Learning Management System — LMS (`FacilityLmsController`)
- **Study Materials (`/lms`):** Publishes subject-wise `PDF`, `Document`, `Video Lecture`, `Recorded Class`, and `Quiz` resources with URLs and descriptions.
- **Online Assignments & Grading:** Creates assignments with due dates and `max_marks`, displays student submissions, and allows faculty/admin to grade submissions (`marks_obtained` + `feedback`).
- **Subject Discussion Forum:** Threaded subject-wise topic discussions posted by authenticated users.

### 4.21 Placement & Career Management (`CareerComplianceController`)
- **Campus Drives & Eligibility (`/placements`):** Schedules `Full-Time` and `Internship` drives linked to `PlacementCompany` records with `package_lpa`, `eligibility_cgpa`, and `drive_date`.
- **Recruitment Pipeline:** Nominates/registers students for drives and tracks selection stages (`Applied` → `Shortlisted` → `Interviewed` → `Selected` → `Rejected`).

### 4.22 Scholarships & Financial Aid (`CareerComplianceController`)
- **Schemes & Applications (`/scholarships`):** Supports `Government`, `Institutional`, `Merit`, `Need-Based`, and `SC/ST/OBC/EWS` scholarship schemes (e.g., NSP Post-Matric SC/ST).
- **Approval & Disbursement Lifecycle:** Tracks `Applied` → `Verified` → `Approved` → `Disbursed` / `Rejected`, automatically recording `disbursed_amount` (from scheme `amount`) and `disbursed_at` date upon disbursement.

### 4.23 Certificates & Verification (`CareerComplianceController`)
- **Digital Certificate Issuance (`/certificates`):** Issues `Bonafide`, `Transfer`, `Migration`, `Character`, `NOC`, `Course Completion`, `Provisional`, `Degree`, and `Duplicate` certificates with unique `CERT-<TYPE>-YYYY-XXX` numbers and 32-character random `verification_token` strings.
- **Print & Token Verification:** Printable certificate view (`/certificates/{certificate}/print`) with verification token & online verification link (`/verify-certificate/{token}`).

### 4.24 Grievance Redressal & Discipline (`CareerComplianceController`)
- **Grievance Cell (`/grievances`):** Logs `Academic`, `Anti-Ragging`, `Harassment`, `Hostel`, `Fee`, and `General` tickets (`GRV-YYYY-XXX`) with a **Confidential Committee Handling** toggle (`is_confidential` masks student identity in the table) and resolution workflow (`Submitted` → `Under Review` → `Resolved` / `Closed` with `resolution_notes`).
- **Disciplinary & Counselling Records:** Logs incident dates, descriptions, actions taken, and counselling notes per student.

### 4.25 Campus Events & Clubs (`CampusCommunityController`)
- **Events Manager (`/events-alumni`):** Creates `Cultural`, `Sports`, `Seminar`, `Workshop`, `Club`, and `Annual Fest` events with venue, date, department, and `budget` (`₹`). *(Note: `EventRegistration` table/model exists in schema for attendance & event certificates.)*

### 4.26 Alumni Association (`CampusCommunityController`)
- **Alumni Directory & Mentorship (`/events-alumni`):** Registers graduates with batch year, course, current company, designation, city, mentor availability flag (`is_mentor`), and cumulative `donation_total` (`₹`).

### 4.27 Accreditation & Statutory Compliance (`CampusCommunityController`)
- **Compliance Repository (`/accreditation-research`):** Logs institutional quality & regulatory metrics across **`NAAC`**, **`NIRF`**, **`AISHE`**, **`UGC`**, **`AICTE`**, **`NBA`**, and **`IQAC`** frameworks with `cycle_year`, `criterion`, `metric_code`, `score_or_value`, department, and `evidence_url`.

### 4.28 Research & Innovation (`CampusCommunityController`)
- **Research, Grants & Patents (`/accreditation-research`):** Tracks `Faculty Publication`, `Student Project`, `Research Grant`, `Patent`, `Conference`, and `Incubation` entries with principal investigator/author, funding agency, `grant_amount` (`₹`), publication venue, `patent_no`, year, and status (`Ongoing`, `Published`, `Granted`, `Completed`).

### 4.29 Communication & Notifications (`CampusCommunityController`)
- **Multi-Channel Broadcast (`/communication`):** Publishes announcements targeted to `All`, `Students`, `Faculty`, `Parents`, or `Department` across `Portal`, `WhatsApp`, `SMS`, `Email`, or `Push`, with an **Emergency Alert** flag (`is_emergency`).
- **Dispatch Log:** Non-portal broadcasts write dispatch records to `notification_logs` (currently targeting up to 10 active students per broadcast) for delivery auditing.

### 4.30 System Administration & RBAC (`SettingsController`)
- **Multi-Campus & Multi-College Setup (`/settings`):** Create and edit `Campus` locations and affiliated `College` units (university affiliation, AISHE code, NAAC grade, principal name), plus manage master `institution_name` and key-value `SystemSetting` entries.
- **RBAC Visibility & Audit Trail:** Displays all configured roles/descriptions and latest 30 `AuditLog` events (`LOGIN`, `LOGOUT`, `COLLEGE_UPDATED`, `CAMPUS_UPDATED`, `SETTING_UPDATED`, `DB_BACKUP`).
- **Data Export & Backup:** One-click **Student SIS CSV Export** and **JSON Database Snapshot Backup**.

---

## 5. Dashboards, Analytics, Reports & Exports

| Category | Implemented Artifact / Capability | Route / Source |
|---|---|---|
| **Executive Dashboard** | 10 live KPI cards, 3 Chart.js visualizations (Course Enrollment Bar, Finance Doughnut, Grade Distribution Pie), Upcoming Exams & Recent Announcements | `GET /dashboard` (`dashboard/index.blade.php`) |
| **Role Dashboards** | Student Portal (attendance %, fee balance, timetable, library, receipts), Faculty Portal (teaching load, timetable, leaves), Parent Portal (multi-ward switcher, attendance, fees, marks) | `GET /portal/student`, `/portal/faculty`, `/portal/parent` |
| **Printable Documents** | Print-ready HTML/CSS templates (`window.print()`, `@media print`) for: **Student ID Card**, **Exam Admit Card**, **SGPA/CGPA Marksheet Transcript**, **Admission Receipt**, **Fee Payment Receipt**, **Employee Salary Payslip**, and **Digital Certificate** | `students.id_card`, `exams.admit_card`, `exams.marksheet`, `admissions.receipt`, `fees.receipt`, `payroll.payslip`, `certificates.print` |
| **CSV Export** | Streams UTF-8 CSV (`students_export_YYYYMMDD_HHMMSS.csv`) with Student ID, Admission No, Full Name, Email, Phone, Course, Department, Semester, Category, Status | `GET /settings/export-students` |
| **JSON Backup** | Streams JSON snapshot (`college_erp_backup_YYYYMMDD_HHMMSS.json`) containing `campuses`, `colleges`, `students`, and `settings` | `GET /settings/backup` |

---

## 6. Indian Business & Compliance Features

Verified directly in migrations, controllers, and seeders:
- **Indian Currency Formatting:** All fee structures, student ledgers, vouchers, department budgets, fixed assets, procurement POs, salaries, payroll deductions, library fines (`₹5/day`), scholarships, event budgets, alumni donations, and research grants use INR (`₹`) with `number_format()`.
- **NEP 2020 & CBCS Support:** Course-level `nep_2020_enabled` and `cbcs_enabled` flags; subject types (`AECC`, `SEC`, `GE`, `Core`, `Elective`, `Practical`, `Project`); 10-point CBCS grading (`O` to `F`) and weighted SGPA calculation.
- **Reservation Categories:** Standardized `General`, `OBC`, `SC`, `ST`, `EWS` across admission applications, student profiles, and category-wise fee structures.
- **Aadhaar Privacy & Consent:** Admission form captures optional 12-digit `aadhaar_number` with explicit `aadhaar_consent` checkbox; Student SIS stores only `aadhaar_last4`.
- **Indian Statutory Payroll & Tax:** Employee profiles store `pan_number`, `uan_number`, `esi_number`, `bank_account_no`, and `ifsc_code`; payroll computes **PF (12% of Basic)**, **ESI (0.75% of Gross)**, **Professional Tax (₹200)**, and **TDS**, generating `NEFT-...` bank references.
- **GST & TDS Accounting / Vendor KYC:** `FinancialVoucher` supports `gst_amount` and `tds_amount`; `Vendor` records store `gstin` and `pan`.
- **Indian Payment Modes:** Fee collection supports `UPI`, `Card`, `NetBanking`, `Cash`, `Cheque`, and `DD` (with Razorpay integration setting in `system_settings`).
- **Indian Higher-Ed Accreditation & Scholarships:** Dedicated `NAAC`, `NIRF`, `AISHE` (`aishe_code` on `colleges`), `UGC`, `AICTE`, `NBA`, and `IQAC` compliance repository; Government/NSP (`SC/ST/OBC/EWS`) scholarship workflows; Anti-Ragging grievance category.
- **Messaging Channel Hooks:** `WhatsApp`, `SMS`, `Email`, and `Push` channels modeled in `announcements` and `notification_logs`, with `whatsapp_provider` stored in `system_settings`.

---

## 7. Data Model & Core Entities

All 74 domain models extend `App\Models\BaseModel` (`$guarded = ['id']`), alongside `App\Models\User` (`Authenticatable`):

| Domain Group | Eloquent Models / Tables | Key Relationships |
|---|---|---|
| **Institution & RBAC** | `Campus`, `College`, `AcademicYear`, `FinancialYear`, `AcademicSession`, `Role`, `Permission` (`role_permission`), `User`, `SystemSetting`, `AuditLog` | `Campus` hasMany `College`; `User` belongsTo `Role`, `Campus`, `College`; `Role` belongsToMany `Permission` |
| **Admissions & SIS** | `AdmissionEnquiry`, `EnquiryFollowup`, `AdmissionApplication`, `Student`, `StudentGuardian`, `StudentDocument` | `AdmissionEnquiry` hasMany `EnquiryFollowup`; `Student` belongsTo `User`, `College`, `Department`, `Course`, `ClassSection` and hasMany `StudentGuardian`, `StudentDocument` |
| **Academics & Timetable** | `Department`, `Course`, `Subject`, `AcademicCalendar`, `ClassSection`, `SubjectAllocation`, `TimetableSlot` | `Department` hasMany `Course`; `Course` hasMany `Subject`, `ClassSection`; `TimetableSlot` links `ClassSection`, `Subject`, `Employee` (faculty & substitute) |
| **Attendance & Exams** | `StudentAttendance`, `EmployeeAttendance`, `AttendanceCorrection`, `Exam`, `ExamSchedule`, `ExamRegistration`, `ExamMark` | `Exam` belongsTo `Course`, `AcademicSession` and hasMany `ExamSchedule`, `ExamRegistration`, `ExamMark`; `ExamMark` links `Exam`, `Subject`, `Student` |
| **HR & Payroll** | `Employee`, `EmployeeLeave`, `EmployeeEvaluation`, `SalaryStructure`, `Payroll` | `Employee` hasOne `SalaryStructure` and hasMany `EmployeeLeave`, `Payroll`, `EmployeeEvaluation`, `SubjectAllocation` |
| **Fees, Finance & Procurement** | `FeeStructure`, `StudentFeeAccount`, `FeePayment`, `ChartOfAccount`, `FinancialVoucher`, `DepartmentBudget`, `FixedAsset`, `Vendor`, `PurchaseRequisition`, `PurchaseOrder`, `InventoryItem` | `StudentFeeAccount` hasMany `FeePayment`; `FinancialVoucher` links debit/credit `ChartOfAccount` & `Department`; `PurchaseOrder` links `Vendor` & `PurchaseRequisition` |
| **Library, Hostel, Transport & LMS** | `LibraryBook`, `LibraryIssue`, `Hostel`, `HostelRoom`, `HostelAllocation`, `HostelActivity`, `TransportVehicle`, `TransportRoute`, `TransportAllocation`, `LmsMaterial`, `LmsAssignment`, `LmsSubmission`, `LmsDiscussion` | `LibraryBook` hasMany `LibraryIssue`; `Hostel` hasMany `HostelRoom`; `TransportRoute` belongsTo `TransportVehicle`; `LmsAssignment` hasMany `LmsSubmission` |
| **Career, Community & Compliance** | `PlacementCompany`, `PlacementDrive`, `PlacementApplication`, `Scholarship`, `ScholarshipApplication`, `Certificate`, `Grievance`, `DisciplinaryRecord`, `CampusEvent`, `EventRegistration`, `Alumnus`, `AccreditationRecord`, `ResearchRecord`, `Announcement`, `NotificationLog` | `PlacementDrive` belongsTo `PlacementCompany` and hasMany `PlacementApplication`; `Scholarship` hasMany `ScholarshipApplication`; `CampusEvent` hasMany `EventRegistration` |

---

## 8. APIs, Automation & Integrations

- **REST APIs:** None implemented (`routes/api.php` is absent; `bootstrap/app.php` configures JSON exception rendering for `api/*`, and exposes Laravel's `/up` health check endpoint).
- **Console Commands & Scheduling:** `routes/console.php` contains only Laravel's default `inspire` command; no custom Artisan commands or scheduled cron jobs are defined.
- **Integration Touchpoints & Multi-Campus Readiness:**
  - **Multi-Campus / Multi-College Schema:** Supports multiple `Campus` and `College` entities under one installation with `campus_id` and `college_id` foreign keys on `users`, `departments`, `students`, and `employees`.
  - **External Service Configs:** `system_settings` stores integration labels for `payment_gateway` (`Razorpay (UPI / Cards / NetBanking)`) and `whatsapp_provider` (`Meta WhatsApp Business Cloud API`), while `transport_vehicles` includes `gps_device_id` fields for fleet tracking.

---

## 9. Deployment & Hosting Readiness

### Compatibility with Thrumble Managed Hosting & Standard Environments
- **Database Portability:** `.env.example` defaults to **SQLite** (`DB_CONNECTION=sqlite`) with database-backed sessions, cache, and queues (`SESSION_DRIVER=database`, `CACHE_STORE=database`, `QUEUE_CONNECTION=database`), making single-server or managed hosting deployment fast with zero Redis/daemon requirements. Also verified compatible with **MySQL / MariaDB** via `.env`.
- **Rich Demo Seeder:** `DatabaseSeeder` invokes `CollegeErpSeeder`, populating 2 campuses, 2 colleges, 3 departments, 5 courses, 5 subjects, 4 employees with payroll, 6 students with attendance/fees/exam marks, 3 library books, hostel/transport records, LMS items, placement drives, scholarships, certificates, NAAC/NIRF/AISHE records, research grants/patents, and 4 pre-configured demo user accounts (password: `password`):
  - **Super Admin:** `admin@thrumble.college`
  - **Faculty:** `faculty@thrumble.college`
  - **Student:** `student@thrumble.college`
  - **Parent:** `parent@thrumble.college`
- **Build & Setup Scripts:** Standard `composer run setup` in `composer.json` handles `.env` copy, key generation, migrations, `npm install`, and `npm run build`. No `Dockerfile` is included in the repository.

### Honest Implementation Notes & Current Gaps
1. **Auth Wall on Public-Style Routes:** Although `admissions/public_apply.blade.php`, `admissions/track.blade.php`, and `certificates/verify.blade.php` extend `layouts/guest`, their routes (`/apply`, `/track-application`, `/verify-certificate/{token}`) are nested inside `Route::middleware('auth')` in `routes/web.php` (and `/apply` & `/track-application` also require `role:super_admin`). Unauthenticated guests visiting them are redirected to `/login`.
2. **Simulated Gateways & Messaging:** Online admission payments (`UPI-...`), fee transaction refs (`TXN...`), and SMS/WhatsApp/Email/Push notifications are simulated internally by creating `notification_logs` rows with `status = 'Sent'` rather than calling external Razorpay, Twilio, SMTP, or Meta WhatsApp APIs. Announcements broadcast to at most 10 active students in `CampusCommunityController::storeAnnouncement`.
3. **Text Tokens Instead of Graphic QR/Barcodes:** `certificates/print.blade.php` prints the 32-char `verification_token` string and verification URL rather than rendering an SVG/PNG QR code image; `library/index.blade.php` prints the `LIBxxxxx` barcode string as text.
4. **Browser Print Instead of Server-Side PDF/Excel:** No DomPDF/Snappy/PhpSpreadsheet package is installed; printable views rely on browser `window.print()`. Exports are limited to Student CSV and a partial JSON snapshot (`campuses`, `colleges`, `students`, `settings`).
5. **Exam CGPA & Eligibility Enforcement:** `ExaminationController::marksheet()` displays the same computed weighted GPA (`$sgpa`) for both **SGPA** and **CGPA**. `ExamRegistration::is_eligible` is stored in the database, but `admitCard()` does not block printing when `is_eligible` is `false`.
6. **Granular Permissions & Multi-Tenant Isolation:** `Role`/`Permission` tables exist, but `EnsureRole` checks role slugs (`super_admin`, `faculty`, etc.) rather than `manage.<module>` permissions, and controller queries are not automatically scoped by the logged-in user's `campus_id` or `college_id`.
7. **Read-Only / Seeded-Only Entities in Current UI:** `EventRegistration` has no controller routes yet. Several master/secondary tables (`AcademicYear`, `AcademicSession`, `FinancialYear`, `SubjectAllocation`, `EmployeeEvaluation`, `ChartOfAccount`, `DepartmentBudget`, `FixedAsset`, `Vendor`, `InventoryItem`, `Hostel`, `HostelRoom`, `TransportVehicle`, `TransportRoute`, `PlacementCompany`, `Scholarship`) are seeded and displayed in views without dedicated UI creation forms.
8. **Accounting & Depreciation Nuances:** `FeeFinanceController::storeVoucher()` increments `balance` on both the debit and credit `ChartOfAccount` records rather than applying debit/credit sign rules per account type; `FixedAsset` displays depreciation rates without an automated depreciation calculation job.
