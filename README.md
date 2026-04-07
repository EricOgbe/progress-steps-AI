# Progress Steps Web App

A progress steps app with steps numbered 1 to 4 and Prev/Next buttons.

## Features

- 4 numbered steps with a progress line.
- Prev and Next buttons to navigate.
- Prev disabled at step 1, Next at step 4.
- Blue progress line fills as you advance.

## Getting Started

### Prerequisites

- A web browser

### Running the Project

1. Open `index.html` in your web browser.

Or, to serve locally with a simple server:

If you have Python installed:
```bash
python -m http.server 8000
```

Then open [http://localhost:8000](http://localhost:8000) in your browser.

If you have Node.js installed:
```bash
npx serve .
```

Then open the provided URL in your browser.

## Project Structure

- `index.html` - Main HTML with progress steps and buttons
- `style.css` - Styling for the progress bar and buttons
- `script.js` - Logic for navigation and progress updates