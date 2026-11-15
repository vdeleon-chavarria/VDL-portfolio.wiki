# CSE108-Lab5-VDL
Lab 5: Grades Program

## Course Information
**School:** University of California, Merced

**Course:** CSE 108 - Full Stack Web Development

**Professor:** Ammon Hepworth

**Term:** Fall 2025

**Course Description:** Explores topics related to both front end and backend web development including web security, scalable architecture, web frameworks, databases, and object relational mappers.

**Date of Assignment:** Oct 14, 2025

**Grade Received:** 100/100

---
## Overview
This lab focuses on developing an interactive student grades management website using HTML, CSS, and JavaScript. The objective is to understand how frontend applications communicate with external APIs, manage student records, and dynamically update webpage content.

The project features a grade management interface supporting student grade retrieval, viewing all records, adding students, editing grades, and deleting records. Through this exercise, I gained experience with asynchronous JavaScript, REST API communication, HTTP requests, JSON data processing, DOM manipulation, and frontend interface design.

---
## Private Repository Structure
The original private workspace consists of the following components:
*   `main.html` — Defines the grade management interface, including input fields, action buttons, and the student grades table.
*   `style.css` — Controls webpage layouts, colors, input fields, buttons, and table styling.
*   `script.js` — Implements API communication, student grade operations, input validation, and dynamic content updates.

---
## Architectural Breakdown
1. Grade Management Interface (`main.html`)
The application provides a web-based interface for accessing and managing student grade records.
    *   **Key Challenge:** Organizing multiple grade management operations into a user-friendly interface.
    *   **Design Choice:** Used HTML forms, interactive buttons, and a structured table to display student information.

2. Styling & User Experience (`style.css`)
The application uses CSS to customize the appearance of the grade management interface.
    *   **Key Challenge:** Maintaining consistent layouts across multiple input sections and the grade display table.
    *   **Design Choice:** Applied Flexbox, responsive wrapping, hover effects, and consistent styling to improve usability.

3. API Communication & CRUD Operations (`script.js`)
The application communicates with an external REST API to retrieve and modify student grade records.
    *   **Key Challenge:** Managing asynchronous requests while maintaining accurate information on the webpage.
    *   **Design Choice:** Used JavaScript's fetch() API, async/await, and HTTP methods to perform Create, Read, Update, and Delete (CRUD) operations.
---
## Clean Code Sample (Sanitized Concept)
The following simplified example demonstrates basic asynchronous JavaScript and JSON processing without revealing the project's original API endpoints or grade management implementation.

```js
// Generic asynchronous data retrieval example
async function loadData() {
    try {
        const response = await fetch("/api/example");
        const data = await response.json();

        console.log(data);
    } catch (error) {
        console.error("Unable to load data.");
    }
}
```

---
## Key Technical Takeaways
  *   **REST APIs:** Learned how frontend applications communicate with external services through HTTP requests.
  *   **CRUD Operations:** Implemented fundamental operations for creating, retrieving, updating, and deleting student records.
  *   **JSON Processing:** Practiced converting API responses into JavaScript objects and preparing structured request data.
---