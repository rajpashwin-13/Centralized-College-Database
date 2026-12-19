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
| Environment Configuration | Python-dotenv |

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

The Enrollment entity uses a composite primary key consisting of `student_id` and `course_id` to implement a many-to-many relationship between students and courses while preventing duplicate enrollments.

### Database Concepts Implemented

- Primary and foreign keys
- Composite primary keys
- Relational database design
- SQL queries and JOIN operations
- Data insertion, retrieval and deletion
- Many-to-many relationships
- Referential integrity

## Project Structure

```text
Centralized-College-Database/
├── screenshots/
│   ├── dashboard.png
│   ├── student_management.png
│   ├── instructor_management.png
│   ├── course_management.png
│   └── enrollment_management.png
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
├── .env.example
├── .gitignore
├── app.py
├── database.sql
├── requirements.txt
└── README.md
```

## Installation and Setup

### Prerequisites

- Python 3
- MySQL Server
- Git

### 1. Clone the repository

```bash
git clone https://github.com/rajpashwin-13/Centralized-College-Database.git
cd Centralized-College-Database
```

### 2. Install dependencies

```bash
pip install -r requirements.txt
```

### 3. Configure the database

- Ensure MySQL Server is installed and running.
- Open MySQL Workbench and execute `database.sql` to create and populate the database.
- Create a `.env` file using `.env.example` as a template.

Configure the following environment variables:

```env
DB_HOST=localhost
DB_USER=your_mysql_username
DB_PASSWORD=your_mysql_password
DB_NAME=college_db
SECRET_KEY=your_generated_secret_key
```

Generate a Flask secret key using:

```bash
python -c "import secrets; print(secrets.token_hex(32))"
```

Copy the generated key into the `SECRET_KEY` field in `.env`.

The `.env` file is excluded from version control to protect database credentials and application secrets.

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

- Ashwin Raj P — Team Lead
- Aditya N Poojari
- Ashin K
- Arjun Bhaskar

Developed as an academic mini project at A J Institute of Engineering and Technology, Department of Computer Science and Engineering (Artificial Intelligence and Machine Learning).