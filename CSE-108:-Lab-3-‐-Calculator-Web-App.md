# CSE108-Lab3-VDL
Lab 3: Calculator Web App

## Course Information
**School:** University of California, Merced

**Course:** CSE 108 - Full Stack Web Development

**Professor:** Ammon Hepworth

**Term:** Fall 2025

**Course Description:** Explores topics related to both front end and backend web development including web security, scalable architecture, web frameworks, databases, and object relational mappers.

**Date of Assignment:** Sep 30, 2025

**Grade Received:** 100/100

---
## Overview
This lab focuses on developing an interactive calculator web application using HTML, CSS, and JavaScript. The objective is to understand how JavaScript handles user interactions, performs arithmetic operations, and dynamically updates webpage elements.

The project features a functional calculator supporting basic arithmetic operations, decimal inputs, repeated calculations, and error handling. Through this exercise, I gained experience with JavaScript event listeners, DOM manipulation, conditional statements, and frontend interface design.

---
## Private Repository Structure
The original private workspace consists of the following components:
*   `main.html` — Defines the calculator interface, including the display and interactive buttons.
*   `style.css` — Controls the calculator's layout, colors, button styling, and visual feedback.
*   `myscript.js` — Implements arithmetic operations, button interactions, calculation tracking, and error handling.

---
## Architectural Breakdown
1. Calculator Interface (`main.html`)
The application provides a web-based calculator with a display and buttons for performing arithmetic operations.
    *   **Key Challenge:** Organizing calculator controls into a functional and visually structured interface.
    *   **Design Choice:** Used HTML input elements and buttons to create an interactive calculator layout.

2. Styling & User Experience (`style.css`)
The application uses CSS to customize the calculator's appearance and provide visual feedback during interactions.
    *   **Key Challenge:** Maintaining consistent button alignment and distinguishing different calculator operations.
    *   **Design Choice:** Applied CSS Grid, button styling, and active-state highlighting to improve usability.

3. Arithmetic Operations & Event Handling (`myscript.js`)
The application processes user interactions and performs calculations dynamically using JavaScript.
    *   **Key Challenge:** Managing sequential calculations, decimal inputs, and invalid arithmetic operations.
    *   **Design Choice:** Used event listeners, conditional logic, and state variables to track calculations and update the display.
---
## Clean Code Sample (Sanitized Concept)
The following simplified example demonstrates basic JavaScript DOM manipulation and event handling without revealing the project's original calculator implementation.

```js
// Basic button interaction example
const button = document.querySelector("#sampleButton");
const output = document.querySelector("#output");

button.addEventListener("click", function() {
    output.textContent = "Button clicked!";
});
```

---
## Key Technical Takeaways
  *   **CSS Grid:** Practiced organizing interface components using grid-based layouts.
  *   **JavaScript Fundamentals:** Applied variables, functions, conditional statements, and arithmetic operations.
  *   **Error Handling:** Explored techniques for managing invalid arithmetic operations, including division by zero.
---