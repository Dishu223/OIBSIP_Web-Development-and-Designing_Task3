ZenTask - A Modern To-Do Webapp
ZenTask is a full-featured to-do list application designed with a clean, calming aesthetic and a focus on a professional user experience. 
It goes beyond a basic list to include features like drag-and-drop reordering, due dates, priority levels, and persistent storage.

Live Demo: [https://www.linkedin.com/posts/divyanshu-sharma-9807202b4_oasisinfobyte-oasisinfobytefamily-internship-activity-7361716975997194241-Gduy?utm_source=share&utm_medium=member_desktop&rcm=ACoAAEuRu3AB75E8t7m6nJeN7xTh5wVY6L_KmSI]

Objective
The objective was to build a to-do app that is both beautiful and highly functional, incorporating features found in modern productivity tools. 
The project aimed to demonstrate proficiency in advanced DOM manipulation, data management with local storage, and creating a dynamic, interactive user interface.

Steps Performed
Core Functionality: Implemented full CRUD (Create, Read, Update, Delete) capabilities for tasks. Users can add, edit, delete, and mark tasks as complete.

Data Persistence: All tasks are saved to the browser's localStorage, meaning the user's list is preserved even after closing the browser tab. The task list is loaded from storage on startup.

Advanced Features:

Drag-and-Drop: Users can intuitively reorder their pending tasks by clicking and dragging them into a new position. This was implemented using the browser's native Drag and Drop API.

Due Dates & Priorities: The task creation form includes inputs for an optional due date and a priority level (Low, Medium, High). 
These are displayed as colored tags on the task card, and overdue tasks are visually highlighted.

Real-time Search: A search bar allows users to filter their tasks instantly by title or description as they type.

User Experience:

Progress Bar: A visual progress bar and a text counter show the user how many tasks they have completed.

Dark Mode: A theme-switcher was added to toggle between a light and dark mode for user comfort.

Smooth Animations: CSS transitions were used to create smooth animations for adding, completing, and reordering tasks.

Tools Used
HTML5: For the semantic structure of the form, lists, and task items.

CSS3:

Flexbox: For creating the main layout and aligning elements within task cards.

CSS Custom Properties (Variables): To manage the light and dark mode color schemes.

Transitions & Animations: To provide smooth visual feedback for user actions.

JavaScript (ES6+):

Advanced DOM Manipulation: To dynamically create, update, and move task elements between lists.

Web Storage API (localStorage): To save and retrieve the user's task list.

Drag and Drop API: To implement the task reordering feature.

Outcome
The final product is a polished and professional single-page application that rivals the functionality of many existing to-do apps. This project successfully demonstrates the ability to build a data-driven application on the front-end, manage application state, and implement complex, user-friendly features from scratch.
