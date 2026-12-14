# Web Database & Auth (`Pemrograman Bergerak`)

A PHP + MySQL/MariaDB school assignment featuring two web applications backed by the `database_siswa` database:

1. **[`badgegenerator/`](./badgegenerator/)** — Student Biodata & Profile Badge Viewer (PDO + `LONGBLOB` photo storage).
2. **[`passcrud/`](./passcrud/)** — Authenticated Student Evaluation & Analytics System (HttpOnly cookie auth + Chart.js dashboard).

---

## Repository Structure

```text
web-database-auth/
├── badgegenerator/
│   ├── index.php       # Sidebar + student profile badge UI & add modal
│   ├── logic.php       # PDO connection, BLOB/file upload & CRUD handlers
│   ├── schema.sql      # SQL dump for database_siswa.biodata_siswa
│   └── profile.jpeg    # Sample profile image
└── passcrud/
    ├── login.php       # Login & registration UI (with pre-auth cookie check)
    ├── index.php       # Protected Tailwind + Chart.js analytics dashboard
    ├── auth.php        # ?action=register & ?action=login JSON endpoints
    ├── verify.php      # HttpOnly auth_token cookie verification endpoint
    ├── logout.php      # Clears auth_token cookie
    ├── logic.php       # JSON CRUD, bulk import & analytics engine (nilai_siswa)
    └── koneksi.php     # Centralized PDO MySQL connection
```

*(Backup `.bak` files in both directories are historical snapshots and are not used at runtime.)*

---

## Applications

### 1. `badgegenerator/` — Student Biodata & Profile Viewer

Manages student biodata records and renders a dark-themed profile badge view.

- **Database Table:** `database_siswa.biodata_siswa` (defined in [`badgegenerator/schema.sql`](./badgegenerator/schema.sql)) with columns `id`, `nis`, `nisN`, `nama`, `kelas`, `jurusan`, `rombel`, `alamat`, `nomor_hp`, `foto` (`LONGBLOB`), and `cita_cita`.
- **Backend ([`badgegenerator/logic.php`](./badgegenerator/logic.php)):**
  - Connects via PDO to `localhost` / `database_siswa`.
  - Handles `POST` actions (`create` via `createSiswaWithBlob()` and `delete` via `deleteSiswa()`), including duplicate `NIS`/`NISN` detection (`SQLSTATE 23000` / MySQL error `1062`).
- **Frontend ([`badgegenerator/index.php`](./badgegenerator/index.php)):**
  - Lists all students in a sidebar and displays the selected student's photo, class/major details, contact info, and `cita_cita`.

### 2. `passcrud/` — Authenticated Student Evaluation & Analytics

Provides cookie-authenticated access to a student grade evaluation and analytics dashboard.

- **Authentication Flow:**
  - [`passcrud/login.php`](./passcrud/login.php) checks `verify.php` on load and redirects to `index.php` if already authenticated.
  - [`passcrud/auth.php`](./passcrud/auth.php) handles `?action=register` (`PASSWORD_BCRYPT` hashing) and `?action=login` (generates a 64-char hex token stored in `users.token` and sets an `HttpOnly`, `SameSite=Strict` `auth_token` cookie).
  - [`passcrud/verify.php`](./passcrud/verify.php) validates the `auth_token` cookie against `users` and returns the logged-in user (`id`, `name`, `email`).
  - [`passcrud/logout.php`](./passcrud/logout.php) expires and clears the `auth_token` cookie.
- **Analytics & CRUD ([`passcrud/logic.php`](./passcrud/logic.php)):**
  - Accepts JSON `POST` requests with `action`: `fetch`, `save` (insert/update), `delete`, `clear`, and `import` (append or replace with `ON DUPLICATE KEY UPDATE`).
  - Evaluates scores across `Matematika` (`mtk`), `IPA` (`ipa`), `Technology` (`tech`), and `Engineering` (`eng`) against configurable thresholds (`minSubjectScore`, `minPassedSubjects`, `minAccumulativeAvg`), returning per-student pass/fail status, subject averages, medians, pass rates, and an automated summary insight.

---

## Setup & Prerequisites

- **Stack:** Apache (or PHP built-in server), PHP 8.x with `pdo_mysql`, and MySQL / MariaDB.
- **Database Configuration:**
  1. Create a database named `database_siswa`.
  2. Import [`badgegenerator/schema.sql`](./badgegenerator/schema.sql) for `biodata_siswa`.
  3. For `passcrud/`, ensure `users` (`id`, `name`, `email`, `password`, `token`) and `nilai_siswa` (`id`, `nama`, `kelas`, `mtk`, `ipa`, `tech`, `eng`) tables exist in `database_siswa`.
  4. Update the database credentials (`localhost`, `root`, `''`) in [`badgegenerator/logic.php`](./badgegenerator/logic.php), [`passcrud/koneksi.php`](./passcrud/koneksi.php), and [`passcrud/logic.php`](./passcrud/logic.php) if your local MySQL setup differs.
- **Running:**
  ```bash
  git clone https://github.com/wafi-here/web-database-auth.git
  cd web-database-auth
  php -S localhost:8000
  ```
  Then open `http://localhost:8000/badgegenerator/` or `http://localhost:8000/passcrud/login.php`.
