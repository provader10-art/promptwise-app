# PromptWise

PromptWise is a student-friendly prompt engineering learning site built with plain HTML, CSS, and JavaScript.

## Features
- Dashboard for completed lessons, prompts created, practice sessions, and best quiz score
- Five CRAFT lessons: Context, Role, Action, Format, and Tone
- Interactive prompt builder with a live preview
- Save and copy prompts
- Five-question quiz with instant feedback and score tracking
- Responsive layout for desktop and mobile
- Local progress persistence with the `promptwise_progress_v2` storage key

## Run locally
Open `index.html` in a modern browser. No build step or package installation is required.

## Netlify deployment
This is a static site. The Netlify publish directory is the repository root (`.`) and no build command is needed. If the repository is connected to Netlify, pushes to the connected branch trigger deployments.

## Data and privacy
Progress and saved prompts are stored in the browser's local storage on the current device. There is no account system or backend database in this version. Clearing browser site data removes saved progress and prompts.

## Files
- `index.html` — page structure
- `style.css` — responsive styling
- `app.js` — lessons, prompt builder, quiz, and local progress
- `netlify.toml` — Netlify publish and security-header configuration
- `.gitignore` — common local files to exclude
