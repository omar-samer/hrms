# HRMS Project - Comprehensive Documentation

## Executive Summary

### Project Overview

The **Human Resource Management System (HRMS)** is a comprehensive, full-stack web application designed to streamline and automate human resource operations within educational institutions. This project demonstrates the complete software development lifecycle, from database design through deployment-ready web application development.

The system manages employee information, job assignments, performance evaluations, training programs, and organizational structures across universities, faculties, and departments.

### Key Objectives

- **Centralized HR Data Management**: Consolidate all employee, job, and organizational data in a single, normalized database
- **Performance Tracking**: Enable systematic employee performance evaluation through KPIs and appraisal cycles
- **Training Management**: Facilitate employee development through structured training programs and certification tracking
- **Organizational Hierarchy**: Support complex academic and administrative structures across multiple universities
- **Data Analytics**: Provide insights through views, stored procedures, and business intelligence dashboards
- **Modern Web Interface**: Deliver a responsive, user-friendly interface for HR operations

### Technologies Used

| Layer | Technologies |
|-------|-------------|
| **Database** | MySQL 8.0 |
| **Backend API** | Node.js, Express.js, MySQL2 Driver |
| **Frontend** | React.js 18, React Router DOM 6, Axios |
| **Business Intelligence** | Microsoft PowerBI Desktop |
| **Development Tools** | Visual Studio Code, MySQL Workbench, draw.io |
| **Version Control** | Git, GitHub |

### Project Outcomes

✅ **Database**: 20+ normalized tables with comprehensive constraints, triggers, and stored procedures  
✅ **Backend**: RESTful API with 6 resource controllers and 30+ endpoints  
✅ **Frontend**: 7-page responsive React application with dark/light theme support  
✅ **BI Dashboard**: Interactive PowerBI dashboard with multiple visualizations  
✅ **Documentation**: Complete SQL scripts, code documentation, and ERD diagrams  

---

## Milestone 1: Project Planning & Database Design

### Project Scope and Requirements

The HRMS project was designed to address the complex requirements of managing human resources in academic institutions, which include:

- **Multi-level organizational structures** (University → Faculty → Department)
- **Dual department types** (Academic and Administrative)
- **Complex employee data** (personal info, disabilities, qualifications, insurance)
- **Job management** with hierarchical reporting structures
- **Objective-based performance evaluation** with weighted KPIs
- **Comprehensive training program management**
- **Appeals process** for performance appraisals

### Database Architecture Planning

The database was designed following these principles:

1. **Normalization**: All tables follow 3NF (Third Normal Form) to eliminate redundancy
2. **Referential Integrity**: Extensive use of foreign keys with appropriate ON DELETE actions
3. **Constraint-based Validation**: CHECK constraints for business rules
4. **Hierarchical Levels**: 5-level table dependency structure
5. **Subtype Pattern**: Separate tables for Academic and Administrative departments

### Enhanced Entity-Relationship Diagram (EERD)

The EERD illustrates the complete data model with entities, relationships, and cardinalities:

![HRMS Enhanced Entity-Relationship Diagram](./assets/eerd_diagram_full.png)

**Key Design Decisions:**

- **Weak Entities**: `EMPLOYEE_DISABILITY`, `EDUCATIONAL_QUALIFICATION`, and `PROFESSIONAL_CERTIFICATE` depend on `EMPLOYEE`
- **Associative Entities**: `JOB_ASSIGNMENT` links employees to jobs with contract information
- **Specialization**: `ACADEMIC_DEPARTMENT` and `ADMINISTRATIVE_DEPARTMENT` inherit from `DEPARTMENT`
- **Ternary Relationships**: `EMPLOYEE_KPI_SCORE` relates Assignment, KPI, and Performance Cycle

### Relational Model Design

The relational model translates the EERD into actual database tables with attributes and keys:

![Relational Model - Top Section](./assets/relational_model_top.png)
*Core parent tables: `UNIVERSITY`, `DEPARTMENT`, `EMPLOYEE`, `CONTRACT`, `PERFORMANCE_CYCLE`, `TRAINING_PROGRAM`*

![Relational Model - Middle Section](./assets/relational_model_middle.png)
*Relationship tables: `JOB_ASSIGNMENT`, `EMPLOYEE_TRAINING`, `EMPLOYEE_KPI_SCORE`*

![Relational Model - Bottom Section](./assets/relational_model_bottom.png)
*Dependent tables: `EDUCATIONAL_QUALIFICATION`, `PROFESSIONAL_CERTIFICATE`, `TRAINING_CERTIFICATE`, `APPEAL`*

**Table Organization:**

- **Level 0** (6 tables): Core parent tables with no foreign key dependencies
- **Level 1** (6 tables): Tables dependent on Level 0
- **Level 2** (3 tables): Subtype tables and job objectives
- **Level 3** (3 tables): KPIs, assignments, and training enrollments
- **Level 4** (2 tables): Performance scoring and appraisals
- **Level 5** (2 tables): Appeals and training certificates

---

## Milestone 2: Database Schema Implementation

### Database Creation

The database was created with UTF-8 character encoding to support international characters (important for Arabic names):

```sql
DROP DATABASE IF EXISTS `HRMS_Project`;
CREATE DATABASE `HRMS_Project` DEFAULT CHARACTER SET utf8mb4;
USE `HRMS_Project`;
```

### Table Structure Implementation

**20+ tables** were implemented across 5 hierarchical levels:

#### Level 0: Core Parent Tables (No Dependencies)

**1. EMPLOYEE** - Central table storing all employee information
```sql
CREATE TABLE EMPLOYEE (
    Employee_ID VARCHAR(20) PRIMARY KEY,
    First_Name VARCHAR(50) NOT NULL,
    Middle_Name VARCHAR(50),
    Last_Name VARCHAR(50) NOT NULL,
    Arabic_Name VARCHAR(150),
    Gender VARCHAR(10),
    Nationality VARCHAR(50),
    DOB DATE,
    Employment_Status VARCHAR(20) DEFAULT 'Active',
    -- Contact information
    Mobile_Phone VARCHAR(20),
    Work_Email VARCHAR(100) UNIQUE,
    Personal_Email VARCHAR(100) UNIQUE,
    -- Emergency contact
    Emergency_Contact_Name VARCHAR(100),
    -- Address information
    Residential_City VARCHAR(100),
    -- Medical and criminal clearance
    Medical_Clearance_Status TINYINT(1),
    Criminal_Status TINYINT(1),
    -- Constraints
    CONSTRAINT chk_emp_status CHECK (Employment_Status IN ('Active', 'Probation', 'Leave', 'Retired')),
    CONSTRAINT chk_gender CHECK (Gender IN ('Male', 'Female'))
);
```

**2. DEPARTMENT** - Organizational units
```sql
CREATE TABLE DEPARTMENT (
    Department_ID INT PRIMARY KEY AUTO_INCREMENT,
    Department_Name VARCHAR(100) NOT NULL,
    Department_Type VARCHAR(50),
    Location VARCHAR(100),
    CONSTRAINT chk_dept_type CHECK (Department_Type IN ('Academic', 'Administrative'))
);
```

**3. CONTRACT** - Employment contract types
```sql
CREATE TABLE CONTRACT (
    Contract_ID INT PRIMARY KEY AUTO_INCREMENT,
    Contract_Name VARCHAR(100) NOT NULL,
    Type VARCHAR(50),
    Default_Duration VARCHAR(50),
    CONSTRAINT chk_contract_type CHECK (Type IN ('Permanent', 'Probationary', 'Temporary'))
);
```

**4. PERFORMANCE_CYCLE** - Evaluation periods
**5. TRAINING_PROGRAM** - Training offerings
**6. UNIVERSITY** - Academic institutions

#### Level 1: First-Level Dependencies

**JOB** - Job positions with salary ranges and hierarchical reporting:

```sql
CREATE TABLE JOB (
    Job_ID INT PRIMARY KEY AUTO_INCREMENT,
    Job_Code VARCHAR(20) NOT NULL UNIQUE,
    Job_Title VARCHAR(100) NOT NULL,
    Job_Level VARCHAR(50),
    Min_Salary DECIMAL(10, 2),
    Max_Salary DECIMAL(10, 2),
    Department_ID INT NULL,
    Reports_To INT NULL,
    FOREIGN KEY (Department_ID) REFERENCES DEPARTMENT(Department_ID),
    FOREIGN KEY (Reports_To) REFERENCES JOB(Job_ID),
    CONSTRAINT chk_job_level CHECK (Job_Level IN ('Entry', 'Mid', 'Senior', 'Executive')),
    CONSTRAINT chk_salary CHECK (Min_Salary <= Max_Salary AND Min_Salary > 0)
);
```

**Other Level 1 tables:**
- `FACULTY` (linked to University)
- `EMPLOYEE_DISABILITY` (linked to Employee)
- `SOCIAL_INSURANCE` (linked to Employee)
- `EDUCATIONAL_QUALIFICATION` (linked to Employee)
- `PROFESSIONAL_CERTIFICATE` (linked to Employee)

#### Constraints and Validations

The database implements comprehensive data validation:

**CHECK Constraints:**
- Employment status must be: Active, Probation, Leave, or Retired
- Gender must be: Male or Female
- Contract types: Permanent, Probationary, Temporary
- Job levels: Entry, Mid, Senior, Executive
- Salary validation: Min ≤ Max and Min > 0
- Objective weights: 0-100%
- KPI scores: 1-5 scale
- Date validation: Start date ≤ End date

**UNIQUE Constraints:**
- Employee work and personal emails
- Job codes
- Insurance numbers
- Training program codes

**Foreign Key Actions:**
- `ON DELETE SET NULL`: Preserve records when parent is deleted
- `ON DELETE CASCADE`: Auto-delete child records with parent

### Challenges Encountered

**Challenge 1: Dual Department Types**  
**Solution**: Implemented subtype tables `ACADEMIC_DEPARTMENT` and `ADMINISTRATIVE_DEPARTMENT` that reference the base `DEPARTMENT` table, allowing different foreign key relationships while maintaining data integrity.

**Challenge 2: Self-Referencing Job Hierarchy**  
**Solution**: Used self-referencing foreign key `Reports_To` in the `JOB` table with `ON DELETE SET NULL` to prevent cascading deletions.

**Challenge 3: Complex Employee-Job Relationships**  
**Solution**: Created `JOB_ASSIGNMENT` associative entity to track employment history, contract details, and salary information over time.

---

## Milestone 3: Data Population

### Initial Data Insertion Strategy

Data was inserted following the hierarchical table dependencies to satisfy foreign key constraints:

**Insertion Order:**
1. Level 0 tables (UNIVERSITY, DEPARTMENT, EMPLOYEE, CONTRACT, etc.)
2. Level 1 tables (FACULTY, JOB, employee-related subtables)
3. Level 2 tables (ACADEMIC_DEPARTMENT, ADMINISTRATIVE_DEPARTMENT, JOB_OBJECTIVE)
4. Level 3 tables (OBJECTIVE_KPI, JOB_ASSIGNMENT, EMPLOYEE_TRAINING)
5. Level 4 tables (EMPLOYEE_KPI_SCORE, APPRAISAL)
6. Level 5 tables (APPEAL, TRAINING_CERTIFICATE)

### Sample Data Highlights

**Universities**: Multiple institutions with faculties and departments
**Employees**: 50+ employees with complete personal and professional information
**Jobs**: 30+ job positions across various levels and categories
**Departments**: Academic and administrative units across multiple universities
**Performance Cycles**: Annual and quarterly evaluation periods
**Training Programs**: Various professional development offerings

### Data Integrity Verification

After insertion, data integrity was verified using:

```sql
-- Check for orphaned records
SELECT COUNT(*) FROM JOB_ASSIGNMENT ja
LEFT JOIN EMPLOYEE e ON ja.Employee_ID = e.Employee_ID
WHERE e.Employee_ID IS NULL;

-- Verify constraint compliance
SELECT * FROM JOB WHERE Min_Salary > Max_Salary; -- Should return 0
SELECT * FROM EMPLOYEE WHERE Employment_Status NOT IN ('Active', 'Probation', 'Leave', 'Retired'); -- Should return 0
```

---

## Milestone 4: Database Views

### Purpose and Benefits

Views provide:
- **Data Abstraction**: Simplify complex queries for end users
- **Security**: Restrict access to sensitive columns
- **Performance**: Pre-computed aggregations for dashboards
- **Consistency**: Standardized business logic across applications

### Implemented Views (11 Total)

#### Workforce Analytics Views

**1. Employee Count by Department**
```sql
CREATE OR REPLACE VIEW vw_EmployeeCountByDept AS
SELECT d.Department_Name, COUNT(ja.Employee_ID) AS Employee_Count
FROM DEPARTMENT d
LEFT JOIN JOB j ON d.Department_ID = j.Department_ID
LEFT JOIN JOB_ASSIGNMENT ja ON j.Job_ID = ja.Job_ID AND ja.Status = 'Active'
GROUP BY d.Department_Name;
```

**2. Gender Distribution** - Provides count and percentage breakdown
**3. Employment Status Distribution** - Active, probation, leave, retired counts

#### Job Structure Analytics Views

**4. Jobs by Level** - Groups jobs (Entry, Mid, Senior, Executive)
**5. Salary Statistics by Category** - Min, Max, Average salaries per job category
**6. Active Job Assignments** - Current employee-job relationships

#### Performance Analytics Views

**7. KPI Scores Summary** - Employee performance scores per cycle
```sql
CREATE OR REPLACE VIEW vw_KPIScoresSummary AS
SELECT e.First_Name, e.Last_Name, pc.Cycle_Name, k.KPI_Name, eks.Employee_Score
FROM EMPLOYEE_KPI_SCORE eks
JOIN JOB_ASSIGNMENT ja ON eks.Assignment_ID = ja.Assignment_ID
JOIN EMPLOYEE e ON ja.Employee_ID = e.Employee_ID
JOIN OBJECTIVE_KPI k ON eks.KPI_ID = k.KPI_ID
JOIN PERFORMANCE_CYCLE pc ON eks.Performance_Cycle_ID = pc.Cycle_ID;
```

**8. Appraisals per Cycle** - Average and maximum scores per evaluation period
**9. Full Appraisal Summary** - Complete performance evaluation details

#### Training Analytics Views

**10. Training Participation** - Enrollment counts per program
**11. Training Completion Statistics** - Completed vs. In Progress tracking

#### Organizational Hierarchy View

**vw_OrgHierarchy** - Multi-level organizational structure:
```sql
CREATE OR REPLACE VIEW vw_OrgHierarchy AS
SELECT 
    u.University_Name AS Level1_Org,
    COALESCE(f.Faculty_Name, 'Administration') AS Level2_Unit,
    d.Department_Name AS Level3_Dept,
    COUNT(ja.Employee_ID) AS Headcount
FROM DEPARTMENT d
LEFT JOIN ACADEMIC_DEPARTMENT acad ON d.Department_ID = acad.Department_ID
LEFT JOIN ADMINISTRATIVE_DEPARTMENT admin ON d.Department_ID = admin.Department_ID
LEFT JOIN FACULTY f ON acad.Faculty_ID = f.Faculty_ID
LEFT JOIN UNIVERSITY u ON (admin.University_ID = u.University_ID OR f.University_ID = u.University_ID)
LEFT JOIN JOB j ON d.Department_ID = j.Department_ID
LEFT JOIN JOB_ASSIGNMENT ja ON j.Job_ID = ja.Job_ID AND ja.Status = 'Active'
GROUP BY u.University_Name, f.Faculty_Name, d.Department_Name;
```

---

## Milestone 5: Stored Procedures & Functions

### Stored Procedures (18 Total)

Procedures encapsulate business logic and ensure consistent data manipulation:

#### Employee Management Procedures

**AddNewEmployee** - Creates employee with automatic social insurance record:
```sql
CREATE PROCEDURE AddNewEmployee(
    IN p_EmployeeID VARCHAR(20), 
    IN p_FirstName VARCHAR(50), 
    IN p_LastName VARCHAR(50),
    IN p_Email VARCHAR(100), 
    IN p_DOB DATE, 
    IN p_Gender VARCHAR(10),
    IN p_InsuranceNumber VARCHAR(50)
)
BEGIN
    INSERT INTO EMPLOYEE (Employee_ID, First_Name, Last_Name, Work_Email, DOB, Gender, Employment_Status)
    VALUES (p_EmployeeID, p_FirstName, p_LastName, p_Email, p_DOB, p_Gender, 'Active');
    
    INSERT INTO SOCIAL_INSURANCE (Employee_ID, Insurance_Number, Start_Date, Status)
    VALUES (p_EmployeeID, p_InsuranceNumber, CURDATE(), 'Active');
END
```

**UpdateEmployeeContactInfo** - Updates contact details  
**GetEmployeeFullProfile** - Returns comprehensive employee data across multiple tables

#### Job & Assignment Procedures

**AssignJobToEmployee** - Assigns job with validation:
```sql
CREATE PROCEDURE AssignJobToEmployee(
    IN p_EmpID VARCHAR(20), 
    IN p_JobID INT, 
    IN p_ContractID INT, 
    IN p_StartDate DATE
)
BEGIN
    DECLARE active_count INT;
    
    -- Validate contract exists
    IF NOT EXISTS (SELECT 1 FROM CONTRACT WHERE Contract_ID = p_ContractID) THEN
        SIGNAL SQLSTATE '45000' SET MESSAGE_TEXT = 'Error: Contract does not exist';
    END IF;
    
    -- Prevent overlapping assignments
    SELECT COUNT(*) INTO active_count 
    FROM JOB_ASSIGNMENT 
    WHERE Employee_ID = p_EmpID AND Status = 'Active';
    
    IF active_count > 0 THEN
        SIGNAL SQLSTATE '45000' SET MESSAGE_TEXT = 'Error: Employee already has an active job';
    ELSE
        INSERT INTO JOB_ASSIGNMENT (Employee_ID, Job_ID, Contract_ID, Start_Date, Status)
        VALUES (p_EmpID, p_JobID, p_ContractID, p_StartDate, 'Active');
    END IF;
END
```

**AddJobObjective** - Creates objectives with weight validation (cannot exceed 100%)

#### Performance Management Procedures

**CreatePerformanceCycle** - Initiates evaluation period  
**AddEmployeeKPIScore** - Records individual KPI performance  
**CalculateEmployeeWeightedScore** - Computes overall appraisal score  
**CreateAppraisal** - Generates performance review record  
**SubmitAppeal** - Handles appraisal appeals

#### Training Procedures

**AddTrainingProgram** - Creates new training offering  
**AssignTrainingToEmployee** - Enrolls employee in training  
**RecordTrainingCompletion** - Updates completion status  
**IssueTrainingCertificate** - Generates certificate upon completion

### Functions (15 Total)

Functions return computed values for reuse across queries:

#### Employee Calculations

```sql
-- Get full name
CREATE FUNCTION GetEmployeeFullName(p_EmpID VARCHAR(20)) RETURNS VARCHAR(150)
BEGIN
    DECLARE v_Name VARCHAR(150);
    SELECT CONCAT(First_Name, ' ', Last_Name) INTO v_Name 
    FROM EMPLOYEE WHERE Employee_ID = p_EmpID;
    RETURN v_Name;
END

-- Calculate age
CREATE FUNCTION CalculateAge(p_DOB DATE) RETURNS INT
BEGIN
    RETURN TIMESTAMPDIFF(YEAR, p_DOB, CURDATE());
END

-- Calculate service years
CREATE FUNCTION CalculateServiceYears(p_EmpID VARCHAR(20)) RETURNS INT
BEGIN
    DECLARE v_Years INT;
    SELECT TIMESTAMPDIFF(YEAR, MIN(Start_Date), CURDATE()) INTO v_Years 
    FROM JOB_ASSIGNMENT WHERE Employee_ID = p_EmpID;
    RETURN COALESCE(v_Years, 0);
END
```

#### Performance Calculations

- `CalculateKPIScore` - Computes score based on actual vs. target
- `CalculateWeightedScore` - Applies objective weights
- `GetTotalJobWeight` - Validates objective weight totals
- `GetCycleDuration` - Returns evaluation period length

#### Dashboard Statistics

Functions for real-time dashboard metrics:
- `GetTotalEmployees` / `GetActiveEmployees`
- `GetTotalJobs` / `GetActiveJobs`
- `GetTotalTrainingPrograms`
- `GetTotalCertificates`
- `GetAvgAppraisalScore`

---

## Milestone 6: Database Triggers

### Automated Database Operations

Triggers enforce business rules automatically before or after data modifications:

**1. Validate Objective Weight** - Prevents total weight > 100%
```sql
CREATE TRIGGER trg_validate_obj_weight
BEFORE INSERT ON JOB_OBJECTIVE
FOR EACH ROW
BEGIN
    DECLARE current_total DECIMAL(5,2);
    SELECT COALESCE(SUM(Weight), 0) INTO current_total 
    FROM JOB_OBJECTIVE WHERE Job_ID = NEW.Job_ID;
    
    IF (current_total + NEW.Weight) > 100 THEN
        SIGNAL SQLSTATE '45000' SET MESSAGE_TEXT = 'Error: Total weight cannot exceed 100%';
    END IF;
END
```

**2. Prevent Objective Deletion if KPIs Exist** - Data integrity protection

**3. Prevent Employee Deletion with Active Assignments** - Cannot delete active employees

**4. Auto-Calculate Weighted Score** - Computes weighted KPI scores:
```sql
CREATE TRIGGER trg_calc_weighted_score
BEFORE INSERT ON EMPLOYEE_KPI_SCORE
FOR EACH ROW
BEGIN
    DECLARE kpi_weight DECIMAL(5,2);
    SELECT Weight INTO kpi_weight FROM OBJECTIVE_KPI WHERE KPI_ID = NEW.KPI_ID;
    SET NEW.Weighted_Score = (NEW.Employee_Score * kpi_weight) / 100;
END
```

**5. Prevent Training Program Deletion if Assigned**

**6. Validate Training Certificate Issue** - Ensures completion before certification

### Benefits of Triggers

✅ **Consistency**: Automatic enforcement across all applications  
✅ **Data Integrity**: Business rules validated at database level  
✅ **Reduced Code**: Logic centralized in database, not duplicated in apps  
✅ **Audit Trail**: Can be extended for logging changes  

---

## Milestone 7: Backend API Development

### Technology Stack

- **Runtime**: Node.js 18+
- **Framework**: Express.js 4.18
- **Database Driver**: MySQL2 (with promise support)
- **Middleware**: CORS, Body-Parser
- **Environment**: dotenv for configuration

### Project Structure

```
backend/
├── config/
│   └── database.js          # MySQL connection configuration
├── controllers/
│   ├── employeeController.js
│   ├── departmentController.js
│   ├── jobController.js
│   ├── assignmentController.js
│   ├── trainingController.js
│   └── performanceController.js
├── routes/
│   ├── employeeRoutes.js
│   ├── departmentRoutes.js
│   ├── jobRoutes.js
│   ├── assignmentRoutes.js
│   ├── trainingRoutes.js
│   └── performanceRoutes.js
├── .env                     # Environment variables
├── server.js                # Application entry point
└── package.json
```

### Database Connectivity

**Database Configuration** ([config/database.js](../hrms-web-app/backend/config/database.js)):
```javascript
const mysql = require('mysql2/promise');
require('dotenv').config();

const pool = mysql.createPool({
    host: process.env.DB_HOST,
    user: process.env.DB_USER,
    password: process.env.DB_PASSWORD,
    database: process.env.DB_NAME,
    waitForConnections: true,
    connectionLimit: 10,
    queueLimit: 0
});

module.exports = pool;
```

### API Endpoints Implementation

#### Employee Management API

**Controller**: [employeeController.js](../hrms-web-app/backend/controllers/employeeController.js)

**Endpoints:**
- `GET /api/employees` - Get all employees with department and job info
- `GET /api/employees/:id` - Get specific employee details
- `POST /api/employees` - Create new employee
- `PUT /api/employees/:id` - Update employee information
- `DELETE /api/employees/:id` - Delete employee record
- `GET /api/employees/stats` - Get employee statistics (gender, status distribution)

**Example Implementation:**
```javascript
// Get all employees
exports.getAllEmployees = async (req, res) => {
    try {
        const [rows] = await db.query(`
            SELECT e.*, d.Department_Name, j.Job_Title
            FROM EMPLOYEE e
            LEFT JOIN JOB_ASSIGNMENT ja ON e.Employee_ID = ja.Employee_ID AND ja.Status = 'Active'
            LEFT JOIN JOB j ON ja.Job_ID = j.Job_ID
            LEFT JOIN DEPARTMENT d ON j.Department_ID = d.Department_ID
        `);
        res.json(rows);
    } catch (error) {
        console.error('Error fetching employees:', error);
        res.status(500).json({ error: 'Failed to fetch employees' });
    }
};
```

#### Department Management API
- `GET /api/departments` - List all departments
- `GET /api/departments/:id` - Department details with headcount
- `POST /api/departments` - Create department
- `PUT /api/departments/:id` - Update department
- `DELETE /api/departments/:id` - Delete department

#### Job Management API
- `GET /api/jobs` - All job positions
- `GET /api/jobs/:id` - Job details with objectives
- `POST /api/jobs` - Create new job
- `PUT /api/jobs/:id` - Update job
- `GET /api/jobs/:id/objectives` - Get job objectives and KPIs

#### Assignment Management API
- `GET /api/assignments` - All job assignments
- `GET /api/assignments/:id` - Assignment details
- `POST /api/assignments` - Create assignment
- `PUT /api/assignments/:id` - Update assignment status

#### Training Management API
- `GET /api/training/programs` - All training programs
- `GET /api/training/enrollments` - Employee enrollments
- `POST /api/training/enroll` - Enroll employee
- `PUT /api/training/complete/:id` - Mark training complete

#### Performance Management API
- `GET /api/performance/cycles` - Evaluation cycles
- `GET /api/performance/scores` - KPI scores
- `POST /api/performance/score` - Submit KPI score
- `GET /api/performance/appraisals` - Appraisal records

### Server Configuration

**Main Server** ([server.js](../hrms-web-app/backend/server.js)):
```javascript
const express = require('express');
const cors = require('cors');
const bodyParser = require('body-parser');

const app = express();
const PORT = process.env.PORT || 5000;

// Middleware
app.use(cors());
app.use(bodyParser.json());
app.use(bodyParser.urlencoded({ extended: true }));

// Routes
app.use('/api/employees', require('./routes/employeeRoutes'));
app.use('/api/departments', require('./routes/departmentRoutes'));
app.use('/api/jobs', require('./routes/jobRoutes'));
app.use('/api/training', require('./routes/trainingRoutes'));
app.use('/api/performance', require('./routes/performanceRoutes'));
app.use('/api/assignments', require('./routes/assignmentRoutes'));

// Health check
app.get('/api/health', (req, res) => {
    res.json({ status: 'OK', message: 'HRMS API is running' });
});

app.listen(PORT, () => {
    console.log(`🚀 HRMS Backend Server is running on port ${PORT}`);
});
```

### RESTful API Design Principles

✅ **Resource-based URLs**: `/api/employees`, `/api/jobs`  
✅ **HTTP Methods**: GET (read), POST (create), PUT (update), DELETE (remove)  
✅ **Status Codes**: 200 (success), 201 (created), 404 (not found), 500 (error)  
✅ **JSON Responses**: Consistent data format  
✅ **Error Handling**: Meaningful error messages  

---

## Milestone 8: Frontend Web Application

### Technology Stack

- **Framework**: React.js 18.2
- **Routing**: React Router DOM 6.20
- **HTTP Client**: Axios 1.6
- **Icons**: React Icons 5.5
- **Styling**: Vanilla CSS with custom properties

### Application Architecture

```
frontend/src/
├── components/
│   ├── Sidebar.js           # Navigation sidebar
│   └── Header.js            # Page headers
├── pages/
│   ├── Dashboard.js         # Overview & statistics
│   ├── Employees.js         # Employee management
│   ├── Departments.js       # Department management
│   ├── Jobs.js              # Job catalog
│   ├── JobAssignments.js    # Employee-job assignments
│   ├── Training.js          # Training programs
│   └── Performance.js       # Performance evaluation
├── services/
│   └── api.js               # API service layer
├── App.js                   # Main application
├── index.css                # Global styles & theme
└── index.js                 # React entry point
```

### Theme Management

The application implements a dark/light theme system using React Context:

```javascript
export const ThemeContext = createContext();

function App() {
    const [isDarkMode, setIsDarkMode] = useState(() => {
        const savedTheme = localStorage.getItem('theme');
        return savedTheme ? JSON.parse(savedTheme) : false;
    });

    useEffect(() => {
        localStorage.setItem('theme', JSON.stringify(isDarkMode));
    }, [isDarkMode]);

    const toggleTheme = () => setIsDarkMode(prev => !prev);

    return (
        <ThemeContext.Provider value={{ isDarkMode, toggleTheme }}>
            <div className={`app ${isDarkMode ? 'dark-theme' : 'light-theme'}`}>
                {/* Application content */}
            </div>
        </ThemeContext.Provider>
    );
}
```

### Page Implementations

#### 1. Dashboard Page

**Purpose**: Provides overview of key metrics and recent activities

**Features:**
- Total employee count
- Active assignments
- Training program statistics
- Performance cycle information
- Quick action cards

![Dashboard Page](./assets/frontend_dashboard.jpeg)

*Dashboard showing key HR metrics, statistics cards, and quick access navigation*

#### 2. Employees Page

**Purpose**: Comprehensive employee data management

**Features:**
- Employee list with search and filter
- Add new employee form
- Edit employee details
- View employee profile
- Delete employee (with confirmation)
- Employee statistics (gender, status distribution)

![Employees Page](./assets/frontend_employees.jpeg)

*Employee management interface with comprehensive form for adding/editing employee details*

**Key Implementation Details:**
- Form validation for required fields
- Unique email validation
- Date pickers for DOB
- Dropdown selects for status, gender, marital status
- Emergency contact information
- Address management (residential and permanent)

#### 3. Departments Page

**Purpose**: Organizational unit management

**Features:**
- List all departments (Academic and Administrative)
- Filter by department type
- Add new department
- Edit department details
- View department headcount
- Delete department

![Departments Page](./assets/frontend_departments.jpeg)

*Department management with type filtering and headcount display*

#### 4. Jobs Page

**Purpose**: Job position catalog and management

**Features:**
- Job listings with salary ranges
- Filter by job level (Entry, Mid, Senior, Executive)
- Add new job position
- Edit job details
- View job objectives and KPIs
- Assign job to employee

![Jobs Page](./assets/frontend_jobs.jpeg)

*Job catalog showing positions with salary ranges and level classifications*

#### 5. Job Assignments Page

**Purpose**: Manage employee-job relationships

**Features:**
- View all active and historical assignments
- Create new assignments
- Update assignment status
- View contract details
- Track assignment duration
- End assignments

**Assignment Form Fields:**
- Employee selection
- Job selection
- Contract type selection
- Start date
- Assigned salary
- Status (Active/Inactive)

#### 6. Training Page

**Purpose**: Training program administration

**Features:**
- Training program catalog
- Enroll employees in programs
- Track completion status
- View participation statistics
- Issue certificates
- Filter by program type

![Training Page](./assets/frontend_training.jpeg)

*Training program management with enrollment tracking and completion statistics*

#### 7. Performance Page

**Purpose**: Performance evaluation and appraisal management

**Features:**
- Performance cycle management
- KPI score entry
- Appraisal creation
- View performance history
- Submit appeals
- Performance analytics

![Performance Page](./assets/frontend_performance.jpeg)

*Performance management interface for KPI scoring and appraisals*

### Routing Implementation

```javascript
<Routes>
    <Route path="/" element={<Dashboard />} />
    <Route path="/employees" element={<Employees />} />
    <Route path="/departments" element={<Departments />} />
    <Route path="/jobs" element={<Jobs />} />
    <Route path="/jobs/assignments" element={<JobAssignments />} />
    <Route path="/training" element={<Training />} />
    <Route path="/performance" element={<Performance />} />
</Routes>
```

### API Service Layer

Centralized API calls in [services/api.js](../hrms-web-app/frontend/src/services/api.js):

```javascript
import axios from 'axios';

const API_BASE_URL = 'http://localhost:5000/api';

export const employeeAPI = {
    getAll: () => axios.get(`${API_BASE_URL}/employees`),
    getById: (id) => axios.get(`${API_BASE_URL}/employees/${id}`),
    create: (data) => axios.post(`${API_BASE_URL}/employees`, data),
    update: (id, data) => axios.put(`${API_BASE_URL}/employees/${id}`, data),
    delete: (id) => axios.delete(`${API_BASE_URL}/employees/${id}`),
    getStats: () => axios.get(`${API_BASE_URL}/employees/stats`)
};

// Similar patterns for departments, jobs, training, performance
```

### Responsive Design

The application is fully responsive with:
- Flexible grid layouts
- Mobile-friendly navigation
- Adaptive table designs
- Touch-optimized forms
- Responsive typography

---

## Milestone 9: Integration & Testing

### Frontend-Backend Integration

**Data Flow:**
1. User interacts with React component
2. Component calls API service function
3. Axios sends HTTP request to Express backend
4. Backend controller queries MySQL database
5. Database returns results
6. Backend sends JSON response
7. Frontend updates UI state

**Example Integration:**
```javascript
// Frontend - Employee page
const fetchEmployees = async () => {
    try {
        const response = await employeeAPI.getAll();
        setEmployees(response.data);
    } catch (error) {
        console.error('Error fetching employees:', error);
        setError('Failed to load employees');
    }
};
```

### CRUD Operations Testing

All major operations were tested:

✅ **Create**: Add new employees, jobs, assignments  
✅ **Read**: View lists, individual records, statistics  
✅ **Update**: Edit employee details, update statuses  
✅ **Delete**: Remove records with proper validation  

### Error Handling

Implemented at multiple levels:
- **Database**: Constraint violations, triggers
- **Backend**: Try-catch blocks, validation
- **Frontend**: Error states, user feedback

---

## Milestone 10: Business Intelligence Dashboard

### PowerBI Dashboard Design

The PowerBI dashboard provides interactive visualizations and analytics for HR decision-making.

**Data Source**: Direct connection to MySQL database using ODBC driver

### Key Visualizations

1. **Employee Overview**
   - Total employee count
   - Active vs. inactive breakdown
   - Gender distribution pie chart
   - Employment status donut chart

2. **Department Analytics**
   - Headcount by department
   - Academic vs. administrative split
   - Department growth trends

3. **Job Analytics**
   - Salary distribution by job level
   - Job category breakdown
   - Open positions tracker

4. **Performance Metrics**
   - Average appraisal scores
   - Performance trends over cycles
   - Top performers
   - Performance distribution histogram

5. **Training Analytics**
   - Program participation rates
   - Completion statistics
   - Certificates issued trend
   - Training ROI analysis

### Interactive Features

- **Slicers**: Filter by department, date range, job level
- **Drill-through**: Click charts to see detailed records
- **Cross-highlighting**: Related visuals update together
- **Tooltips**: Hover for additional context

---

## Technologies & Methodologies

### Development Methodologies

**Database Design:**
- Entity-Relationship modeling
- Normalization (3NF)
- Constraint-based validation
- Hierarchical table dependencies

**Backend Development:**
- RESTful API architecture
- MVC (Model-View-Controller) pattern
- Asynchronous programming (async/await)
- Environment-based configuration

**Frontend Development:**
- Component-based architecture
- React Hooks (useState, useEffect, useContext)
- Responsive web design
- Theme system with CSS custom properties

**Testing:**
- Manual integration testing
- API endpoint testing
- UI/UX validation
- Cross-browser compatibility

### Version Control

- Git for source control
- Repository structure with meaningful commits
- Separation of backend and frontend code

---

## Challenges & Solutions

### Challenge 1: Complex Hierarchical Relationships

**Problem**: Academic departments belong to faculties which belong to universities, while administrative departments belong directly to universities.

**Solution**: Implemented subtype tables (`ACADEMIC_DEPARTMENT` and `ADMINISTRATIVE_DEPARTMENT`) that inherit from base `DEPARTMENT` table. Created a unified view (`vw_OrgHierarchy`) that handles both paths seamlessly.

### Challenge 2: Objective Weight Validation

**Problem**: Job objectives must total exactly 100% weight, but this needs validation during insertion and updates.

**Solution**: Created triggers (`trg_validate_obj_weight`) and stored procedures (`AddJobObjective`) that calculate current total and prevent exceeding 100%. Used database-level constraints for guaranteed enforcement.

### Challenge 3: Performance Score Calculations

**Problem**: KPI scores need to be weighted and aggregated, requiring complex calculations.

**Solution**: Implemented automatic weighted score calculation via trigger (`trg_calc_weighted_score`) and stored procedure (`CalculateEmployeeWeightedScore`) to ensure consistency.

### Challenge 4: Frontend State Management

**Problem**: Theme preference needed to persist across sessions and be accessible throughout the component tree.

**Solution**: Implemented React Context API for theme state combined with localStorage for persistence. This avoided prop drilling while maintaining user preferences.

### Challenge 5: Data Integrity with Complex Deletes

**Problem**: Preventing deletion of records that would orphan child records or violate business rules.

**Solution**: Combination of:
- Foreign keys with `ON DELETE SET NULL` or `ON DELETE CASCADE`
- BEFORE DELETE triggers for custom validation
- Backend validation in controllers

---

## Key Achievements & Outcomes

### Database Excellence
✅ **20+ normalized tables** organized in 5 hierarchical levels  
✅ **11 analytical views** for simplified querying  
✅ **18 stored procedures** encapsulating business logic  
✅ **15 functions** for reusable calculations  
✅ **6 triggers** enforcing data integrity automatically  
✅ **Comprehensive constraints** (CHECK, UNIQUE, FOREIGN KEY)  

### Backend API
✅ **RESTful architecture** with 6 resource controllers  
✅ **30+ API endpoints** covering full CRUD operations  
✅ **Connection pooling** for optimal database performance  
✅ **Error handling** at multiple levels  
✅ **CORS enabled** for secure cross-origin requests  

### Frontend Application
✅ **7 fully functional pages** with rich interactions  
✅ **Dark/light theme** with persistent user preference  
✅ **Responsive design** for desktop and mobile  
✅ **Form validation** and error handling  
✅ **Real-time statistics** and data visualization  
✅ **Modern UI/UX** with React best practices  

### Business Intelligence
✅ **Interactive PowerBI dashboard** with multiple visualizations  
✅ **Real-time data** from MySQL database  
✅ **Key performance indicators** for decision-making  
✅ **Drill-through capabilities** for detailed analysis  

### Documentation
✅ **Complete SQL scripts** for all database objects  
✅ **Comprehensive ERD diagrams** (EERD and Relational Model)  
✅ **Well-structured codebase** with clear separation of concerns  
✅ **This professional documentation** covering all milestones  

---

## Future Enhancements

### Authentication & Authorization
- User login system with JWT tokens
- Role-based access control (Admin, HR Manager, Employee)
- Permission-based feature access
- Audit logs for sensitive operations

### Enhanced Features
- **Document Management**: Upload and store employee documents (contracts, certificates, IDs)
- **Leave Management**: Request, approve, and track employee leave
- **Payroll Integration**: Salary calculation based on assignments and deductions
- **Recruitment Module**: Job posting, application tracking, interview scheduling
- **Mobile Application**: React Native app for mobile access
- **Email Notifications**: Automated emails for appraisals, training, etc.

### Performance Optimization
- Caching layer (Redis) for frequently accessed data
- Database indexing optimization
- Query performance tuning
- Lazy loading for large datasets

### Advanced Analytics
- Predictive analytics for performance trends
- Machine learning for training recommendations
- Advanced reporting with custom filters
- Export capabilities (PDF, Excel)

### DevOps
- Containerization with Docker
- CI/CD pipeline (GitHub Actions)
- Automated testing (Jest, Mocha)
- Production deployment (AWS, Azure)

---

## Conclusion

The HRMS project successfully demonstrates a complete full-stack application development lifecycle, from conceptual database design through deployment-ready web application. The system effectively manages complex organizational structures, employee lifecycle, performance evaluation, and training administration.

### Learning Outcomes

**Database Design:**
- Mastered normalization and ERD modeling
- Implemented complex relationships and constraints
- Created reusable stored procedures and functions
- Developed automated triggers for data integrity

**Backend Development:**
- Built RESTful APIs with Express.js
- Implemented MVC architecture
- Managed database connections efficiently
- Handled errors and edge cases

**Frontend Development:**
- Created responsive SPA with React
- Implemented routing and state management
- Designed intuitive user interfaces
- Integrated frontend with backend APIs

**Business Intelligence:**
- Connected PowerBI to MySQL database
- Created meaningful visualizations
- Designed interactive dashboards

### Project Impact

This HRMS provides a solid foundation for managing human resources in educational institutions, with capabilities for:
- Streamlined employee data management
- Systematic performance evaluation
- Structured training and development
- Data-driven decision making through analytics

The modular, well-documented architecture ensures the system can be extended and maintained efficiently, making it a scalable solution for growing organizations.

---

**Project Completed**: December 2025  
**Technologies**: MySQL, Node.js, Express.js, React.js, PowerBI  
**Total Development Time**: Multiple milestones from planning to deployment  

This documentation provides a comprehensive overview of the HRMS project. For specific implementation details, please refer to the source code files and SQL scripts in the project repository.
