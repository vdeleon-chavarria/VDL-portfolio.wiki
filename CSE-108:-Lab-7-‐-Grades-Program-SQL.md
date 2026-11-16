# CSE108-Lab6-VDL
Lab 7: Grades Program using SQL database

## Course Information
**School:** University of California, Merced

**Course:** CSE 108 - Full Stack Web Development

**Professor:** Ammon Hepworth

**Term:** Fall 2025

**Course Description:** Explores topics related to both front end and backend web development including web security, scalable architecture, web frameworks, databases, and object relational mappers.

**Date of Assignment:** Oct 28, 2025

**Grade Received:** 100/100

---
## Overview
This lab focuses on developing a full-stack student grades management application using Python, Flask, SQLAlchemy, SQLite, HTML, CSS, and JavaScript. The objective is to understand relational database integration, Object-Relational Mapping (ORM), and persistent data management within a web application.

The project expands on the previous Flask-based grades management website by replacing JSON file storage with a SQLite database. The application supports retrieving student grades, adding new students, updating existing grades, and deleting student records. Through this exercise, I gained experience with database models, SQLAlchemy queries, RESTful API development, and frontend-backend integration.

---
## Private Repository Structure
The original private workspace consists of the following components:
*   `app.py` — Implements the Flask backend, SQLAlchemy database model, REST API endpoints, and student grade operations.
*   `templates/main.html` — Defines the student grades management interface, including input fields, action buttons, and a grades table.
*   `static/style.css` — Controls webpage layouts, colors, buttons, input fields, and table styling.
*   `static/script.js` — Handles frontend API requests, user interactions, and dynamic content updates.
*   `instance/grades.db` — SQLite database storing student grade records.

---
## Architectural Breakdown
1. Flask Backend & REST API (`app.py`)
The application uses Python's Flask framework to provide a backend service for managing student grade records.
    *   **Key Challenge:** Maintaining communication between the frontend interface and a database-backed server.
    *   **Design Choice:** Used Flask routes and RESTful HTTP methods to process student record operations.

2. Database Integration & SQLAlchemy (`app.py` & `grades.db`)
The backend uses SQLAlchemy to manage student information through a relational SQLite database.
    *   **Key Challenge:** Transitioning from file-based JSON storage to structured database persistence.
    *   **Design Choice:** Implemented an SQLAlchemy model and ORM queries to create, retrieve, update, and delete student records.

3. Frontend Interface & API Integration (`main.html` & `script.js`)
The application provides an interactive webpage that communicates with the Flask backend.
    *   **Key Challenge:** Retrieving and modifying student information while maintaining accurate webpage content.
    *   **Design Choice:** Used JavaScript's fetch() API, asynchronous functions, and DOM manipulation to connect frontend controls with backend operations.
---
## Clean Code Sample (Sanitized Concept)
The following simplified example demonstrates basic SQLAlchemy model creation without revealing the project's original database schema, API endpoints, or grade management implementation.

```py
from flask import Flask
from flask_sqlalchemy import SQLAlchemy

app = Flask(__name__)
app.config["SQLALCHEMY_DATABASE_URI"] = "sqlite:///example.db"

db = SQLAlchemy(app)

# Generic database model
class Example(db.Model):
    id = db.Column(db.Integer, primary_key=True)
    description = db.Column(db.String(100))
```

---
## Key Technical Takeaways
  *   **SQLAlchemy ORM:** Learned how to interact with relational databases using Python classes and ORM queries.
  *   **SQLite Database:** Gained experience storing and managing persistent application data in a relational database.
  *   **Database Modeling:** Practiced defining database tables, primary keys, fields, and constraints.
---