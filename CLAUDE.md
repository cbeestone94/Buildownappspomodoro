# CLAUDE.md

## Project Overview

This is a Pomodoro Timer web application built with vanilla HTML, CSS, and JavaScript. The Pomodoro Technique uses timed work sessions (25 minutes) followed by short breaks (5 minutes) to improve productivity.

## Tech Stack

- **HTML5** - Structure and markup
- **CSS3** - Styling with modern features (flexbox, CSS variables, transitions)
- **Vanilla JavaScript** - Timer logic and DOM manipulation
- **Google Fonts** - Inter font family

## File Structure

```
├── index.html      # Main HTML structure
├── styles.css      # All styling and layout
├── script.js       # Timer logic and event handlers
├── README.md       # Project readme
└── TODO.md         # Task tracking
```

## Key Features

- 25-minute work sessions / 5-minute rest sessions
- Start/Pause timer functionality
- Reset timer to current mode's default
- Toggle between Work and Rest modes
- Dynamic document title showing remaining time
- Visual feedback for active timer state

## Development Guidelines

### Code Style

- Use vanilla JavaScript (no frameworks)
- Keep CSS in `styles.css` (no inline styles)
- Use semantic HTML elements
- Maintain consistent 4-space indentation

### CSS Conventions

- Use rem units for sizing
- Color scheme: `#001941` (primary dark), `#f8fafc` (background)
- Border radius: 16px for buttons, 32px for container
- Use box-shadow for depth/elevation effects

### JavaScript Patterns

- Timer state managed via `timeLeft`, `timerId`, `isWorkMode` variables
- DOM elements cached at top of file
- Event listeners attached at bottom of file
- Functions: `updateDisplay()`, `toggleTimer()`, `toggleMode()`, `resetTimer()`

## Running the Project

Open `index.html` directly in a browser - no build step or server required.

## Testing

Manual testing in browser. Verify:
1. Timer counts down correctly
2. Start/Pause toggles work
3. Reset returns to mode default time
4. Mode toggle switches between 25min/5min
5. Document title updates with time
