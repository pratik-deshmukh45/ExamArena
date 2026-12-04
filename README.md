# ExamArena — Role-Based Timed MCQ Examination & Skill Analytics Platform

ExamArena is a web-based examination and analytics platform developed as an Engineering Project-Based Learning (PBL) application. It allows students to attempt timed Multiple Choice Question (MCQ) examinations, receive instant results, review answers, track topic-wise performance, and compete through leaderboards.

Teachers can create and manage examinations, while administrators manage users, roles, and platform content.

## 1. Project Objectives

- Provide students with an online platform for MCQ examination practice.
- Conduct timed examinations with automatic submission.
- Generate instant results and performance reports.
- Help students identify strong and weak topics.
- Allow teachers to create and manage examinations.
- Maintain a reusable question bank.
- Provide administrators with user-management and content-moderation facilities.

## 2. Features and User Roles

### Student Module
- View all available published examinations.
- Attempt timed MCQ tests.
- Navigate questions using the question palette.
- Mark questions for review.
- Automatic exam submission when time expires.
- Get instant scores and pass/fail results.
- Review correct answers with explanations.
- Track topic-wise performance and accuracy.
- View examination history and leaderboards.

### Teacher Module
- Create and edit examinations.
- Set exam title, subject, topic, duration, marks, and passing percentage.
- Add questions manually.
- Import questions from the shared question bank.
- Save examinations as drafts or publish them.
- View student submissions and results.
- Analyse student performance and class statistics.

### Admin Module
- Create Student, Teacher, and Admin accounts.
- Assign and modify user roles.
- Activate or suspend user accounts.
- Delete user accounts.
- Manage platform users.
- Moderate examinations and question bank content.

## 3. Technology Stack

**Frontend:**
- HTML5
- Tailwind CSS
- JavaScript (Vanilla JS)

**Backend:**
- PHP (REST API)

**Database:**
- MySQL / MariaDB

**Development Environment:**
- XAMPP
- Apache Server
- phpMyAdmin

**Other Technologies:**
- Font Awesome 6.5.1

## 4. Database Structure

The project uses five main relational database tables:

| Table Name | Description |
|---|---|
| users | Stores user details, password hashes, roles, and account status. |
| question_bank | Stores reusable MCQ questions, options, correct answers, and explanations. |
| tests | Stores examination details, duration, marks, and publishing status. |
| test_questions | Connects questions with examinations. |
| submissions | Stores student attempts, scores, percentages, answers, and performance breakdowns. |

Database SQL file: `examarena.sql`

## 5. System Requirements

- XAMPP Server
- PHP 7.4 or PHP 8.x
- MySQL 5.7+ or MariaDB 10.4+
- Google Chrome, Mozilla Firefox, Microsoft Edge, or Safari
- JavaScript enabled

## 6. Installation and Setup

Follow these steps to run ExamArena locally.

### Step 1: Clone the Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

Replace `YOUR_GITHUB_REPOSITORY_URL` with your actual GitHub repository URL.

### Step 2: Move the Project

Place the project folder inside:

```text
C:\xampp\htdocs\ExamArena
```

### Step 3: Start XAMPP

1. Open XAMPP Control Panel.
2. Start Apache.
3. Start MySQL.

### Step 4: Import the Database

1. Open your browser.
2. Visit `http://localhost/phpmyadmin/`.
3. Create the database using the name required by your PHP configuration.
4. Select the database.
5. Click the Import option.
6. Select `examarena.sql`.
7. Click Import.

### Step 5: Configure Database Connection

Open your PHP database configuration file and configure:

- Database host
- Database name
- MySQL username
- MySQL password

Use your local XAMPP database settings. Do not upload private passwords or credentials to GitHub.

### Step 6: Run the Project

Open your browser and visit:

```text
http://localhost/ExamArena/
```

ExamArena should now run on your local server.

## 7. How to Use

1. Open the ExamArena website.
2. Register or log in using your account.
3. Access the dashboard according to your assigned role.
4. Students can attempt published examinations and check their results.
5. Teachers can create examinations and manage questions.
6. Administrators can manage users and moderate platform content.

## 8. Security and Integrity

- Passwords are stored using secure password hashing.
- Role-Based Access Control (RBAC) separates Student, Teacher, and Admin permissions.
- Self-registration for the Admin role is prohibited.
- Examination grading is performed on the server.
- Correct answers are not exposed to students during an active examination.
- Database relationships maintain data integrity.

## 9. Project Team

| Name | Roll Number |
|---|---|
| Prasad Devche | CO2519 |
| Pratik Deshmukh | CO2520 |

## 10. Institution

**Zeal Education Society's Zeal College of Engineering & Research (ZCOER), Pune**

Department of Computer Engineering

Class: S.Y. B.Tech – Division E

## 11. Project Tagline

**Practice. Compete. Improve. Achieve.**

---

*ExamArena — Making examination practice smarter, more interactive, and performance-driven.*
