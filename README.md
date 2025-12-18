# University ERP System

A robust, Java-based Enterprise Resource Planning (ERP) system designed for educational institutions. This application manages the entire academic lifecycle, from student enrollment to grade processing, using a layered architecture (Service-DAO-UI) and a MySQL backend.

##  Architecture & Tech Stack
- __Language:__ Java (JDK 17+)
- __GUI:__ Java Swing (Custom-painted panels, `GridBagLayout`)
- __Database:__ MySQL (Relational Schema with complex Joins)
- __Build Tool:__ Maven
- __Security:__ SHA-256 Password Hashing, Role-Based Access Control (RBAC)
- __Architecture:__ 3-Tier Layered Architecture (Presentation Layer $\to$ Service Layer $\to$ Data Access Layer)

##  Key Modules

### 1.  Student Module
- __Course Registration:__ Real-time seat availability checks and conflict detection.
- __Academic Progress:__ View detailed transcripts, GPA calculations, and completed credits.
- __Timetable:__ Visual weekly schedule generation based on enrolled sections.
- __Profile Management:__ Update personal details and manage security credentials.

### 2.  Instructor Module
- __Grade Management:__ Digital Gradebook for inputting/editing student marks.
- __Analytics:__ automated calculation of Class Averages, Medians, and Grade Distributions.
- __Roster Management:__ View enrolled students and download class lists as CSV.

### 3.  Admin Module
- __User Management:__ Add/Remove Users (Students, Instructors, Admins).
- __Course Management:__ Create courses, assign prerequisites, and schedule sections.
- __System Maintenance:__
  - __Backup/Restore:__ One-click Database Backup and Recovery tools.
  - __Notifications:__ Broadcast system-wide alerts to specific user groups.

##  Database Design
The system relies on a normalized SQL schema including:
- `Users` & `AuthCredentials` (Security)
- `Courses`, `Sections`, `TimeSlots` (Scheduling)
- `Enrollments` & `Grades` (Academic Records)

##  How to Run

### Prerequisites
1. MySQL Server installed and running.
2. Java JDK 17+.
3. Maven.

### Setup
1. __Database Setup:__
   Run the scripts in `sql scripts/` to initialize the schema and seed data:
   ```sql
   source sql scripts/auth_db_seed.sql;
   source sql scripts/erp_db_seed.sql;
   ```
2. __Build & Run:__
   ```bash
   mvn clean install
   java -jar target/University-ERP-1.0.jar
   ```
