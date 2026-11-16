# CSE108-Final-VDL
Final Project: Hosted Live Web App

## Course Information
**School:** University of California, Merced

**Course:** CSE 108 - Full Stack Web Development

**Professor:** Ammon Hepworth

**Term:** Fall 2025

**Course Description:** Explores topics related to both front end and backend web development including web security, scalable architecture, web frameworks, databases, and object relational mappers.

**Date of Assignment:** Dec 15, 2025

**Grade Received:** 90/100

**Final Project:** Minute4Thoughts - Social Media Web Application ([https://github.com/dinopenut/final-project](https://github.com/dinopenut/final-project))

---
## Overview
This final project focuses on developing Minute4Thoughts, a full-stack social media web application using Python, Flask, SQLAlchemy, SQLite, HTML, CSS, and JavaScript. The objective is to apply web development concepts to create an interactive platform that supports user accounts, social interactions, and temporary content sharing.

The application allows users to create profiles, publish posts that automatically expire after four minutes, follow other users, and interact with content through multiple reactions. Through this project, I gained experience with user authentication, relational databases, RESTful APIs, file uploads, background task scheduling, and frontend-backend integration.

---
## Private Repository Structure
The original private workspace consists of the following components:
*   `app.py` — Configures the Flask application, database connection, authentication management, and webpage routing.
*   `models.py` — Defines SQLAlchemy models for users, posts, followers, likes, and reactions.
*   `routes/auth.py` — Handles account registration, login, logout, and authentication.
*   `routes/user.py` — Manages user profiles, account updates, follower relationships, and user-generated content.
*   `routes/post.py` — Implements post creation, deletion, image uploads, and reaction functionality.
*   `routes/feed.py` — Retrieves and organizes posts for the social media feed.
*   `services/cleanup.py` — Handles the removal of expired posts.
*   `services/scheduler.py` — Configures automated background tasks for post expiration.
*   `templates/` — Contains HTML templates for the login, home, account, settings, and post creation pages.
*   `static/` — Contains JavaScript files, CSS styling, and application images.
*   `static/uploads/` — Stores uploaded profile pictures and post images.
*   `instance/data.db` — SQLite database storing application records.
---
## Architectural Breakdown
1. Flask Backend & Application Architecture (`app.py` & `routes/`)
The application uses Flask to provide backend services and organize functionality into separate modules.
    *   **Key Challenge:** Managing multiple application features while maintaining organized backend code.
    *   **Design Choice:** Used Flask Blueprints and RESTful routes to separate authentication, user management, posts, and feed operations.

2. User Authentication & Profile Management (`auth.py` & `user.py`)
The application supports account registration, login, profile customization, and user discovery.
    *   **Key Challenge:** Managing user sessions and protecting account-specific operations.
    *   **Design Choice:** Integrated Flask-Login, password hashing, and session-based authentication to manage user access.

3. Relational Database & Social Interactions (`models.py`)
The backend uses SQLAlchemy and SQLite to manage user information, posts, follower relationships, and reactions.
    *   **Key Challenge:** Maintaining relationships between users and their social interactions.
    *   **Design Choice:** Implemented relational database models with primary keys, foreign keys, and ORM relationships.

4. Temporary Posts & Automated Expiration (`post.py` & `services/`)
The application allows users to publish text and image posts that automatically expire after four minutes.
    *   **Key Challenge:** Managing time-sensitive content and removing expired records.
    *   **Design Choice:** Used expiration timestamps and APScheduler background tasks to manage temporary posts.

5. Social Feed & Interactive Features (`feed.py` & `static/`)
The application provides a dynamic feed where users can view posts, follow accounts, and interact through different reactions.
    *   **Key Challenge:** Keeping displayed content synchronized with database changes and user interactions.
    *   **Design Choice:** Used asynchronous JavaScript requests, DOM manipulation, and Flask API endpoints to update content dynamically.

6. Image Management & Frontend Design (`templates/` & `static/`)
The application supports image uploads, profile customization, and multiple interconnected webpages.
    *   **Key Challenge:** Managing uploaded images while maintaining a consistent and interactive user interface.
    *   **Design Choice:** Used Pillow for image processing and HTML, CSS, and JavaScript for frontend functionality.
---
## Clean Code Sample (Sanitized Concept)
The following simplified example demonstrates basic Flask routing and JSON responses without revealing the project's original authentication system, database schema, social media features, or implementation-specific logic.

```py
from flask import Flask, jsonify

app = Flask(__name__)

@app.route("/example", methods=["GET"])
def example():
    return jsonify({
        "message": "Application is running"
    })

if __name__ == "__main__":
    app.run()
```

---
## Key Technical Takeaways
  *   **Full-Stack Development:** Integrated Python, Flask, HTML, CSS, JavaScript, and SQLite into an interactive social media application.
  *   **Background Task Scheduling:** Used APScheduler to automate the removal of expired posts.
  *   **Datetime Management:** Worked with timestamps, expiration periods, and timezone-aware datetime operations.
  *   **Application Architecture:** Strengthened my understanding of integrating authentication, databases, frontend interfaces, and scheduled services into a larger software project.
---