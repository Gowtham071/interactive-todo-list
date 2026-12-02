# Interactive To-Do List with LocalStorage

A dynamic, persistent task manager web application built with Vanilla JavaScript, HTML5, and CSS3 for the **InternCircle Internship** project.

## Features Implemented
- **Add & Manage Tasks:** Add new tasks with empty-input validation, toggle completion status, and delete individual tasks.
- **State-Driven Rendering:** Uses a `tasks` array and a central `render()` function to rebuild the UI cleanly on every state change.
- **Event Delegation:** Single click listener on the `<ul>` element handles both task completion and deletion by task `id`.
- **Persistent Storage (`localStorage`):** Uses `save()` (`JSON.stringify`) and `load()` (`JSON.parse` wrapped in `try/catch`) so tasks remain intact across page reloads without breaking on corrupted storage.
- **Filters & Counter:** Displays remaining active tasks count, **All / Active / Done** filters, and a **Clear completed** action.

## Project Structure
```text
interactive-todo-list/
├── index.html   # Semantic HTML form, list, filters & counter
├── style.css    # Responsive dark-themed styling & line-through completed state
├── app.js       # State array, event delegation, filters & localStorage logic
└── README.md    # Project documentation
```
