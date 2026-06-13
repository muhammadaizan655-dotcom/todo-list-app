# To-Do List Application

A simple yet powerful to-do list application with local storage functionality. Built with vanilla HTML, CSS, and JavaScript.

## Features

✅ **Add Tasks** - Easily add new tasks with categories
✅ **Categories** - Organize tasks by categories (General, Work, Personal, Shopping, Health)
✅ **Mark Complete** - Check off completed tasks
✅ **Edit Tasks** - Modify existing tasks
✅ **Delete Tasks** - Remove individual tasks
✅ **Filter Tasks** - Filter by status or category
✅ **Statistics** - View total, active, and completed tasks
✅ **Local Storage** - Automatically saves to browser's local storage
✅ **Responsive Design** - Works on all devices
✅ **Beautiful UI** - Modern gradient design with smooth animations

## How to Use

1. **Open** `index.html` in your web browser
2. **Add a Task** - Type your task in the input field, select a category, and click "Add" or press Enter
3. **Mark Complete** - Click the checkbox next to a task to mark it as completed
4. **Edit Task** - Click the pencil icon to edit a task
5. **Delete Task** - Click the trash icon to delete a task
6. **Filter Tasks** - Use the filter buttons to view:
   - All tasks
   - Only active tasks
   - Only completed tasks
   - Tasks by category (Work, Personal, etc.)
7. **Clear Actions**:
   - "Clear Completed" - Delete all completed tasks
   - "Clear All" - Delete all tasks

## Data Persistence

All tasks are automatically saved to your browser's local storage. Your tasks will persist even after you close and reopen the browser.

## Browser Compatibility

- Chrome/Edge (recommended)
- Firefox
- Safari
- Opera
- Any modern browser with ES6 support

## File Structure

```
todo-list-app/
├── index.html      # HTML structure
├── styles.css      # Styling and animations
├── script.js       # JavaScript logic
└── README.md       # Documentation
```

## Local Storage Details

Tasks are stored in localStorage under the key `todos` as a JSON array. Each task contains:

```json
{
  "id": 1234567890,
  "text": "Task description",
  "category": "work",
  "completed": false,
  "createdAt": "12/13/2024, 10:30:45 AM"
}
```

## Tips

- Use the keyboard shortcut (Enter key) to quickly add tasks
- Click on filter buttons to organize your tasks
- The statistics at the top help you track your progress
- Tasks are color-coded by category for easy identification

## Technical Details

### Local Storage
- All todos are saved automatically to `localStorage['todos']`
- Data persists across browser sessions
- Maximum storage is typically 5-10MB per domain

### Functions
- `addTodo()` - Adds a new task
- `deleteTodo(id)` - Deletes a task by ID
- `editTodo(id)` - Edits a task by ID
- `toggleTodo(id)` - Marks a task as complete/incomplete
- `clearCompleted()` - Removes all completed tasks
- `clearAll()` - Removes all tasks
- `saveTodos()` - Saves todos to localStorage
- `loadTodos()` - Loads todos from localStorage
- `render()` - Re-renders the UI

## License

Free to use and modify for personal or commercial projects.

## Future Enhancements

Possible improvements:
- Export/Import tasks as JSON or CSV
- Due dates and reminders
- Priority levels
- Dark mode
- Drag and drop to reorder
- Cloud sync with backend
- Mobile app version