# CSE108-Lab4-VDL
Lab 4: Calculator Web App using React and Material UI components

## Course Information
**School:** University of California, Merced

**Course:** CSE 108 - Full Stack Web Development

**Professor:** Ammon Hepworth

**Term:** Fall 2025

**Course Description:** Explores topics related to both front end and backend web development including web security, scalable architecture, web frameworks, databases, and object relational mappers.

**Date of Assignment:** Oct 6, 2025

**Grade Received:** 100/100

---
## Overview
This lab focuses on developing an interactive calculator web application using React, JavaScript, and CSS. The objective is to understand component-based web development, state management, and dynamic user interactions using the React framework.

The project features a calculator supporting basic arithmetic operations, decimal inputs, repeated calculations, and error handling. Through this exercise, I gained experience with React functional components, React Hooks, Material UI components, event handling, and frontend interface design.

---
## Private Repository Structure
The original private workspace consists of the following components:
*   `src/App.js` — Main React component implementing the calculator interface, arithmetic operations, and state management.
*   `src/App.css` — Defines the calculator's layout, colors, button styling, and visual feedback.
*   `src/index.js` — Entry point responsible for rendering the React application.
*   `src/index.css` — Contains global webpage styling.
*   `src/App.test.js` — Contains the initial React testing configuration and sample test.
*   `public/index.html` — HTML template used to load the React application.
*   `package.json` — Defines project dependencies, scripts, and configuration.
*   `package-lock.json` — Records installed dependency versions.

---
## Architectural Breakdown
1. React Component Structure (`App.js`)
The application uses a React functional component to organize the calculator interface and its interactive elements.
    *   **Key Challenge:** Managing user interactions while keeping the interface synchronized with application data.
    *   **Design Choice:** Used React components and Material UI elements to build a dynamic calculator interface.

2. State Management & Arithmetic Operations (`App.js`)
The application processes numerical inputs, arithmetic operations, and calculation results using React Hooks.
    *   **Key Challenge:** Tracking user inputs, selected operators, and repeated calculations.
    *   **Design Choice:** Applied the useState Hook and event handlers to maintain calculation states and update the display.

3. Interface Styling & Layout (`App.css`)
The application uses CSS to customize the calculator's appearance and organize interactive controls.
    *   **Key Challenge:** Maintaining consistent button alignment and providing visual feedback for selected operations.
    *   **Design Choice:** Used CSS Grid, Flexbox, and conditional styling to create an organized interface.
---
## Clean Code Sample (Sanitized Concept)
The following simplified example demonstrates basic React state management and event handling without revealing the project's original calculator implementation.

```js
import React, { useState } from "react";

function SampleApp() {
    const [message, setMessage] = useState("Hello!");

    return (
        <div>
            <p>{message}</p>
            <button onClick={() => setMessage("Updated!")}>
                Click Me
            </button>
        </div>
    );
}

export default SampleApp;
```

---
## Key Technical Takeaways
  *   **React Fundamentals:** Strengthened my understanding of functional components, JSX, and component-based architecture.
  *   **React Hooks:** Practiced using useState to manage dynamic application data.
  *   **Material UI:** Gained experience using prebuilt React components to construct interactive interfaces.
---