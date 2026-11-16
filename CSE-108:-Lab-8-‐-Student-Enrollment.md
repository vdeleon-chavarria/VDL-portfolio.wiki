# CSE108-Lab8-VDL
Lab 8: Student Enrollment Web App

## Course Information
**School:** University of California, Merced

**Course:** CSE 108 - Full Stack Web Development

**Professor:** Ammon Hepworth

**Term:** Fall 2025

**Course Description:** Explores topics related to both front end and backend web development including web security, scalable architecture, web frameworks, databases, and object relational mappers.

**Date of Assignment:** Nov 18, 2025

**Grade Received:** 300/300

---
## Overview
This lab focuses on developing a full-stack course management application using Python, Flask, Flask-Login, SQLAlchemy, SQLite, HTML, CSS, and JavaScript within a project team. The objective is to understand user authentication, role-based access control, relational database management, and frontend-backend integration.

The project expands on the previous database-driven application by introducing login functionality and separate interfaces for students, professors, and administrators. The application supports course enrollment, class management, student grading, and administrative operations. Through this exercise, I gained experience with Flask-Login, user sessions, database relationships, RESTful APIs, and role-based application architecture.

---
## Private Repository Structure
The original private workspace consists of the following components:
*   `app.py` — Configures the Flask application, user sessions, authentication routes, and administrative views.
*   `models.py` — Defines SQLAlchemy database models for users, classes, and enrollments.
*   `routes/student_routes.py` — Handles student course enrollment, schedule viewing, and course withdrawal.
*   `routes/professor_routes.py` — Implements professor-specific course management and student grading operations.
*   `routes/admin_routes.py` — Provides administrative functionality for managing users, classes, and enrollments.
*   `templates/homepage.html` — Defines the login interface.
*   `templates/courseDisplay.html` — Displays course information based on user roles.
*   `templates/addCourses.html` — Provides the interface for browsing and adding courses.
*   `templates/inspectCourses.html` — Displays detailed course information.
*   `static/lab8.js` — Handles frontend interactions, API requests, and dynamic content updates.
*   `static/style.css` — Defines webpage layouts, navigation, forms, and interface styling.
*   `instance/records.db` — SQLite database storing user, course, and enrollment records.
*   `static/breakdance.gif` — Multimedia asset used in the application.

---
## Architectural Breakdown
1. User Authentication & Session Management (`app.py`)
The application integrates Flask-Login to manage user sessions and support role-based navigation.
    *   **Key Challenge:** Organizing authentication and session handling for different user roles.
    *   **Design Choice:** Used Flask-Login, session management, and role-checking methods to structure access to application features.

2. Relational Database & SQLAlchemy (`model.py`)
The backend manages user accounts, class information, and student enrollments through a SQLite database.
    *   **Key Challenge:** Maintaining relationships between students, professors, classes, and enrollment records.
    *   **Design Choice:** Used SQLAlchemy models, foreign keys, and relationships to organize persistent application data.

3. Role-Based Course Management (`routes/`)
The application separates functionality based on three user roles: Student, Professor, and Administrator.
    *   **Key Challenge:** Providing different operations and data access depending on user responsibilities.
    *   **Design Choice:** Organized Flask routes into separate Blueprints with role-specific access checks.

4. Frontend Interface & API Integration (`templates/` & `static/lab8.js`)
The application provides interactive webpages for viewing course information and managing academic records.
    *   **Key Challenge:** Keeping frontend information synchronized with database operations.
    *   **Design Choice:** Used JavaScript, asynchronous HTTP requests, and DOM manipulation to connect user interfaces with backend services.
---
## Clean Code Sample (Sanitized Concept)
The following simplified example demonstrates basic Flask session-based route protection without revealing the project's original authentication system, database schema, or role-specific implementation.

```py
from flask import Flask, jsonify
from flask_login import LoginManager, login_required

app = Flask(__name__)
login_manager = LoginManager(app)

@app.route("/example")
@login_required
def example():
    return jsonify({"message": "Protected endpoint"})

```

---
## Key Technical Takeaways
  *   **Flask Framework:** Strengthened my understanding of backend web development, routing, and application configuration.
  *   **Flask-Login:** Gained experience integrating user authentication and session management into a web application.
  *   **Role-Based Access Control:** Practiced organizing application functionality around student, professor, and administrator roles.
---