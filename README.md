# Centralized College Database Management System

A web-based database management system designed to centralize and manage student, instructor, department, course and enrollment records.

Built using Flask and MySQL, the application provides a responsive dashboard for managing academic data while demonstrating relational database design, SQL operations and referential integrity.

## Features

- Dashboard displaying key academic statistics.
- Student record management with search functionality.
- Instructor management with department associations.
- Course management with instructor and department assignments.
- Student enrollment and course allocation.
- Dynamic search and filtering.
- Responsive interface with sidebar navigation.
- Relational database integration using primary and foreign keys.

## Tech Stack

| Component | Technology |
|---|---|
| Frontend | HTML5, CSS3, Bootstrap 5, JavaScript |
| Backend | Python, Flask |
| Database | MySQL |
| Template Engine | Jinja2 |
| Database Connector | MySQL Connector/Python |

## Database Design

The database consists of five interconnected tables:

| Table | Description |
|---|---|
| Department | Stores department information |
| Student | Maintains student records |
| Instructor | Stores instructor details and department associations |
| Courses | Maintains course details and instructor assignments |
| Enrollment | Manages student-course relationships |

The Enrollment table establishes a many-to-many relationship between students and courses using foreign keys.

### Entity Relationship Diagram

```mermaid
erDiagram
    DEPARTMENT |o..o{ INSTRUCTOR : has
    DEPARTMENT |o..o{ COURSES : offers
    INSTRUCTOR |o..o{ COURSES : teaches
    STUDENT ||--o{ ENROLLMENT : registers
    COURSES ||--o{ ENROLLMENT : includes

    DEPARTMENT {
        INT department_id PK
        VARCHAR department_name
    }

    STUDENT {
        INT student_id PK
        VARCHAR student_name
        INT year
        INT age
        VARCHAR address
    }

    INSTRUCTOR {
        INT instructor_id PK
        VARCHAR instructor_name
        INT department_id FK
    }

    COURSES {
        INT course_id PK
        VARCHAR course_name
        INT department_id FK
        INT instructor_id FK
        INT course_duration
    }

    ENROLLMENT {
        INT student_id PK, FK
        INT course_id PK, FK
    }
```

The Enrollment entity uses a composite primary key consisting of
`student_id` and `course_id` to implement a many-to-many relationship
between students and courses while preventing duplicate enrollments.


### Database Concepts Implemented

- Primary and foreign keys
- Relational database design
- SQL queries and JOIN operations
- Data insertion, retrieval and deletion
- Many-to-many relationships
- Referential integrity

## Project Structure

```text
Centalized-College-Database/
├── static/
│   ├── style.css
│   └── script.js
├── templates/
│   ├── base.html
│   ├── index.html
│   ├── students.html
│   ├── instructors.html
│   ├── courses.html
│   ├── enrollment.html
│   └── add_student.html
├── app.py
├── database.sql
├── README.md
└── .gitignore
```

## Installation and Setup

### 1. Clone the repository

```bash
git clone https://github.com/rajpashwin-13/Centralized-College-Database.git
cd Centalized-College-Database
```

### 2. Install dependencies

```bash
pip install flask mysql-connector-python
```

### 3. Configure the database

- Ensure MySQL Server is running.
- Execute `database.sql` in MySQL Workbench.
- Copy `.env.example` to `.env`.
- Configure your MySQL credentials and generate a Flask secret key.

### 4. Run the application

```bash
python app.py
```

### 5. Access the application

Open the following URL in your browser:

http://127.0.0.1:5000

## Application Screenshots

### Dashboard
![Dashboard](screenshots/dashboard.png)

### Student Management
![Student Management](screenshots/student_management.png)

### Instructor Management
![Instructor Management](screenshots/instructor_management.png)

### Course Management
![Course Management](screenshots/course_management.png)

### Enrollment Management
![Enrollment Management](screenshots/enrollment_management.png)

## Contributors

- Ashwin Raj P - Team Lead
- Aditya N Poojari
- Ashin K
- Arjun Bhaskar

Developed as an academic mini project at A J Institute of Engineering and Technology, Department of Computer Science and Engineering (Artificial Intelligence and Machine Learning).