# CSE108-Lab6-VDL
Lab 6: Grades Program with REST API

## Course Information
**School:** University of California, Merced

**Course:** CSE 108 - Full Stack Web Development

**Professor:** Ammon Hepworth

**Term:** Fall 2025

**Course Description:** Explores topics related to both front end and backend web development including web security, scalable architecture, web frameworks, databases, and object relational mappers.

**Date of Assignment:** Oct 21, 2025

**Grade Received:** 100/100

---
## Overview
This lab focuses on developing a full-stack student grades management application using Python, Flask, HTML, CSS, and JavaScript. The objective is to understand backend development, RESTful API design, and communication between frontend applications and web servers.

The project expands on the previous grades management website by introducing a Flask backend that handles student records through HTTP requests. The application supports retrieving grades, adding students, updating records, and deleting student information. Through this exercise, I gained experience with Flask routing, REST APIs, Cross-Origin Resource Sharing (CORS), JSON-based data storage, and frontend-backend integration.

---
## Private Repository Structure
The original private workspace consists of the following components:
*   `app.py` — Implements the Flask backend, REST API endpoints, student grade operations, and JSON file management.
*   `main.html` — Defines the student grades management interface, including input fields, action buttons, and a grades table.
*   `style.css` — Controls webpage layouts, colors, buttons, input fields, and table styling.
*   `script.js` — Handles frontend API requests, user interactions, input validation, and dynamic content updates.
*   `grades.json` — Stores student grade records in JSON format.

---
## Architectural Breakdown
1. Flask Backend & REST API (`app.py`)
The application uses Python's Flask framework to provide a backend service for managing student grade records.
    *   **Key Challenge:** Establishing communication between the frontend interface and backend server.
    *   **Design Choice:** Implemented Flask routes and RESTful HTTP methods to handle student record operations.

2. Data Management & JSON Storage (`app.py` & `grades.json`)
The backend manages student information through file-based JSON storage.
    *   **Key Challenge:** Maintaining student records between application executions.
    *   **Design Choice:** Used Python's JSON module to load, modify, and save structured student data.

3. Frontend Interface & API Integration (`main.html` & `script.js`)
The application provides an interactive webpage that communicates with the Flask backend.
    *   **Key Challenge:** Processing asynchronous requests while displaying accurate student information.
    *   **Design Choice:** Used JavaScript's fetch() API, async/await, and DOM manipulation to connect frontend controls with backend operations.
---
## Clean Code Sample (Sanitized Concept)
The following simplified example demonstrates basic Flask routing and JSON responses without revealing the project's original grade management endpoints or implementation.

```py
// Generic asynchronous data retrieval example
from flask import Flask, jsonify

app = Flask(__name__)

@app.route("/example", methods=["GET"])
def example():
    return jsonify({"message": "API is running"})

if __name__ == "__main__":
    app.run()
```

---
## Key Technical Takeaways
  *   **Flask Framework:** Learned how to create backend web applications using Python and Flask.
  *   **REST API Development:** Practiced implementing HTTP GET, POST, PUT, and DELETE operations.
  *   **Full-Stack Development:** Gained experience connecting frontend webpages with a Python backend.
  *   **JSON Data Management:** Used JSON serialization and deserialization to store and retrieve structured information.
---