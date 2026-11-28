# Human Resource Management System (HRMS)

A full-stack **Human Resource Management System (HRMS)** engineered for educational institutions to manage university/faculty/department hierarchies, employee lifecycles, job assignments, KPI-based performance evaluations, training programs, and business intelligence analytics.

---

## ✨ Key Features

- **Multi-Level Organizational Hierarchy**: Supports Universities, Faculties, and specialized Academic & Administrative Departments.
- **Comprehensive Employee Lifecycle**: Manages employee profiles, educational qualifications, professional certifications, disabilities, social insurance, and contracts.
- **Job & Assignment Management**: Tracks job descriptions, salary ranges, hierarchical reporting structures, job objectives, and active/historical employee job assignments.
- **KPI & Performance Appraisal Engine**: Automated objective weight validation (100% total enforcement), weighted KPI score calculation, appraisal cycles, and employee appeals.
- **Training & Certification Tracking**: Administers training programs, employee enrollments, completion statuses, and issued certificates.
- **Interactive PowerBI Analytics**: Business intelligence dashboard connected to MySQL for workforce demographics, department headcount, salary distributions, and performance metrics.
- **Modern Full-Stack Web App**: Responsive React 18 interface (with dark/light mode) powered by a RESTful Node.js + Express + MySQL2 backend API.

---

## 🏗️ Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Database** | MySQL 8.0 (3NF Schema, 20+ Tables, Views, Stored Procedures, Functions, Triggers) |
| **Backend API** | Node.js, Express.js, `mysql2` Connection Pool, REST Architecture |
| **Frontend Web App** | React.js 18, React Router DOM 6, Axios, React Icons, Custom CSS Themes |
| **Business Intelligence** | Microsoft PowerBI Desktop (`.pbix`) |
| **System Modeling** | Enhanced Entity-Relationship Diagram (EERD) & Relational Schema (draw.io) |

---

## 📂 Repository Structure

```text
HRMS/
├── analytics/
│   └── HR Dashboard (DB).pbix                  # Interactive PowerBI analytics dashboard
├── database/
│   ├── HRMS Tables creation.sql                # Complete 3NF database schema (20+ tables)
│   ├── HRMS Views.sql                          # 11 analytical & reporting SQL views
│   ├── HRMS Functions.sql                      # 15 custom SQL functions
│   ├── HRMS Procedures.sql                     # 18 stored procedures for business logic
│   ├── HRMS Triggers.sql                       # 6 automated triggers for data integrity
│   ├── Insertions for HRMS.sql                 # Initial seed data
│   └── Additional Insertions for HRMS.sql      # Extended dataset for analytics & testing
├── docs/
│   ├── HRMS_Project_Documentation.md           # Full 10-Milestone Technical Documentation
│   ├── assets/                                 # EERD, Relational Model & UI Screenshots
│   ├── diagrams/
│   │   ├── EERD.drawio.pdf                     # Enhanced Entity-Relationship Diagram (PDF)
│   │   └── Relational Model.drawio.pdf         # Relational Schema Diagram (PDF)
│   └── presentation/
│       └── HRMS presentation.pptx              # Project Presentation Deck
├── hrms-web-app/
│   ├── backend/                                # Node.js + Express REST API
│   │   ├── config/database.js                  # MySQL connection pool configuration
│   │   ├── controllers/                        # Route controllers (Employees, Jobs, etc.)
│   │   ├── routes/                             # Express API route definitions
│   │   ├── .env.example                        # Environment variable template
│   │   └── server.js                           # Express server entry point
│   └── frontend/                               # React 18 Single-Page Application
│       ├── public/                             # Static assets
│       └── src/
│           ├── components/                     # Reusable UI layout (Sidebar, Header)
│           ├── pages/                          # 7 core application views
│           └── services/api.js                 # Axios API client service layer
└── README.md
```

---

## 🗄️ Database Architecture

### Enhanced Entity-Relationship Diagram (EERD)
![HRMS EERD](./docs/assets/eerd_diagram_full.png)

---

## 🖥️ Application Previews

| Dashboard | Employees Management |
| :---: | :---: |
| ![Dashboard](./docs/assets/frontend_dashboard.jpeg) | ![Employees](./docs/assets/frontend_employees.jpeg) |

| Departments | Jobs Catalog |
| :---: | :---: |
| ![Departments](./docs/assets/frontend_departments.jpeg) | ![Jobs](./docs/assets/frontend_jobs.jpeg) |

| Training Programs | Performance Appraisals |
| :---: | :---: |
| ![Training](./docs/assets/frontend_training.jpeg) | ![Performance](./docs/assets/frontend_performance.jpeg) |

---

## 🚀 Getting Started

### 1. Database Setup (MySQL 8.0+)

Run the SQL scripts inside the `database/` folder in the following order:

1. `database/HRMS Tables creation.sql`
2. `database/HRMS Triggers.sql`
3. `database/HRMS Functions.sql`
4. `database/HRMS Procedures.sql`
5. `database/HRMS Views.sql`
6. `database/Insertions for HRMS.sql`
7. `database/Additional Insertions for HRMS.sql`

### 2. Backend Setup

```bash
cd hrms-web-app/backend
npm install
cp .env.example .env
```

Update `.env` with your local MySQL credentials:

```env
DB_HOST=127.0.0.1
DB_USER=root
DB_PASSWORD=your_mysql_password
DB_NAME=HRMS_Project
PORT=5000
```

Start the backend API server:

```bash
npm start
```
The API will be available at `http://localhost:5000/api` (Health check: `GET /api/health`).

### 3. Frontend Setup

```bash
cd hrms-web-app/frontend
npm install
npm start
```
The React web application will launch at `http://localhost:3000`.

---

## 📖 Full Documentation

For an in-depth walkthrough of all 10 milestones—including schema normalization, SQL triggers/procedures, REST API specifications, React architecture, and PowerBI visualizations—see **[docs/HRMS_Project_Documentation.md](./docs/HRMS_Project_Documentation.md)**.
