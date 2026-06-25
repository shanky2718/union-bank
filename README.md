# Union Bank - Analytical Data Processing Portal

A secure, responsive, and interactive data visualization web application designed for **Union Bank**. This portal features dual implementations: a dependency-free **Pure Frontend (HTML5/CSS3/ES6)** and a **Modern Component Stack (Vite + React.js + PHP API REST + SQLite)**.

---

## 📁 Project Structure

```
union-bank/
├── pure-frontend/
│   ├── index.html             # Login & Dashboard unified Single Page App
│   ├── style.css              # Custom styling (Bank theme, CSS vars, transitions)
│   ├── app.js                 # App controller (Auth, SheetJS Excel parsing, Chart.js)
│   └── sample_financials.xlsx # Demo Excel file (Month, Revenue, Expenses, Transactions)
├── php-backend/
│   ├── config/
│   │   └── database.php       # SQLite connection helper (PDO instance)
│   ├── database/
│   │   └── schema.sql         # SQL schema definitions for SQLite
│   ├── api/
│   │   ├── auth.php           # Secure authentication REST API (BCRYPT password verifying)
│   │   └── upload.php         # Secure file upload validator & native XLSX XML parser
│   └── setup.php              # Automated SQLite DB creation & test user registration script
├── react-app/
│   ├── package.json           # npm dependencies, scripts, dev configurations
│   ├── vite.config.js         # Vite bundler options
│   ├── index.html             # React entry mounting page
│   ├── src/
│   │   ├── main.jsx           # Mounting execution script
│   │   ├── App.jsx            # State coordinator & views router
│   │   ├── index.css          # CSS styles (Reused from standard style sheet)
│   │   └── components/
│   │       ├── Login.jsx      # Authentication panel component (with API fallback check)
│   │       ├── Dashboard.jsx  # Overview component displaying file statistics
│   │       ├── ExcelUpload.jsx# Excel uploader, table grid preview, and dual-parse engine
│   │       └── GraphGenerator.jsx # Manual chart axis mapper and Canvas renderer component
│   └── tests/
│       ├── mocks/
│       │   └── styleMock.js   # Style mock helper for testing configurations
│       ├── Login.test.jsx     # Jest tests for Login Component
│       ├── ExcelUpload.test.jsx # Jest tests for File Upload Component
│       └── GraphGenerator.test.jsx # Jest tests for Chart logic
├── babel.config.cjs           # Babel configuration for Jest compatibility
├── jest.config.cjs            # Jest runner configurations
└── README.md                  # Implementation manual (This document)
```

---

## 🚀 Execution Guides

### 1. Pure Frontend (No Server Required)

This version is completely standalone. It parses spreadsheet documents client-side using **SheetJS** and compiles responsive graphics via **Chart.js** loaded over secure CDNs.

1. Navigate to the `pure-frontend` directory.
2. Open `index.html` directly in any web browser (Chrome, Edge, Firefox, Safari).
3. Log in with the following demo credentials:
   - **Username**: `admin`
   - **Password**: `UnionBank#2026`
4. Drag and drop the generated `sample_financials.xlsx` (located in the same directory) onto the upload zone.
5. Go to the **Generate Graph** tab to customize charts, filter metrics, and download PNG images or PDF documents.

---

### 2. React Frontend

The React frontend utilizes modular components and registers Chart.js instances reactively.

1. Open a terminal and navigate to the project workspace root directory:
   ```bash
   cd react-app
   ```
2. Install npm dependencies:
   ```bash
   npm install
   ```
3. Start the local development server:
   ```bash
   npm run dev
   ```
4. Access the portal at the URL printed in the console (default: `http://localhost:3000`).

---

### 3. PHP Backend (Secured API REST & SQLite)

The backend exposes secure API endpoints for user authentication, file size validations, mime-type verification, and dependency-free worksheet parsing.

1. Ensure **PHP 7.4+** (with `pdo_sqlite` and `zip` extensions enabled) is installed on your computer.
2. Navigate to the `php-backend` directory and initialize the SQLite database:
   ```bash
   php setup.php
   ```
   This creates a secure database `database/union_bank.db` and registers the administrator account (`admin` / `UnionBank#2026`).
3. Launch PHP's built-in web server:
   ```bash
   php -S localhost:8000
   ```
4. Once the backend server is running on `http://localhost:8000`, both the React and pure HTML applications will automatically switch from mock mode to querying this REST API for operations!

---

## 🧪 Running Automated Jest Tests

We have provided Jest configuration setups along with comprehensive testing stubs verifying form rendering, error state handling, mock spreadsheet inputs, table preview grids, and Chart canvas nodes.

1. Ensure you are in the project root workspace directory.
2. If you haven't run it yet, run npm install in the root to ensure test dependencies compile:
   ```bash
   npm install
   ```
3. Execute Jest:
   ```bash
   npm test
   ```
   *Jest will locate and run all tests matching `*.test.jsx` in the workspace.*

---

## 🔒 Security Best Practices Implemented

- **Prepared Statements**: Used in `auth.php` database calls via PHP's PDO interface to eliminate SQL injection vectors.
- **Password Hashing**: Avoids plain-text database credentials by utilizing one-way BCRYPT hashes (`password_hash`).
- **File Validation Checks**: In `upload.php`, uploads are limited to 2MB, sanitizes the original filename to prevent directory traversal exploits, verifies extensions, and strictly restricts parsed MIME types.
- **XSS Mitigation**: All displayed text inputs (like username fields and filenames) are escaped on render using `htmlspecialchars`.
- **Session Hijacking Mitigation**: Employs cookie directives (`HttpOnly`, `SameSite=Lax`, session regeneration on login) to lock down session tokens.
