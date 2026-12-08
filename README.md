# General Knowledge Quiz Web App

A lightweight, interactive quiz web application built from scratch using vanilla HTML, CSS, and JavaScript. Players answer multiple-choice questions with instant visual feedback, live score tracking, and a dynamic progress bar.

## Features
- **Three-Screen Flow:** Clean transitions between the Start Screen, Quiz Screen, and Results Screen.
- **Dynamic Progress Bar:** Updates automatically as you progress through the questions.
- **Instant Answer Feedback:** Highlights wrong selections in red and reveals the correct answer in green, pausing briefly before advancing to the next question.
- **Double-Click Protection:** Locks answer choices immediately after selection to prevent accidental multiple clicks.
- **Score-Based Result Tiers:** Displays custom feedback messages tailored to your final percentage score.
- **Instant Restart:** Resets the score, question counter, and progress bar to replay with one click.

## Tech Stack
- **HTML5** – Semantic structure for the start, quiz, and result screens
- **CSS3** – Layout styling, transitions, and correct/incorrect state highlights
- **JavaScript (ES6)** – Question bank, DOM manipulation, and quiz state management

## Project Structure
```text
├── index.html   # Page markup and screen containers
├── style.css    # Styling, layout, and feedback animations
└── script.js    # Quiz logic, question data, and score tracking
