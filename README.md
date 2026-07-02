# 🧠 QuizVerse

**QuizVerse** is a premium, production-quality quiz web application built with pure **HTML5, CSS3, and Vanilla JavaScript (ES6)** — no frameworks, no libraries. It features a glassmorphism SaaS-style interface, an animated purple-to-blue gradient background, a 300+ question database spanning 15 categories, live timers, scoring, grading, and persistent high scores via `localStorage`.

![QuizVerse](https://img.shields.io/badge/version-1.0.0-a855f7?style=flat-square) ![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white) ![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-ES6-F7DF1E?style=flat-square&logo=javascript&logoColor=black)

---

## ✨ Features

### 🎨 Premium UI/UX
- Purple → Blue animated gradient background with floating ambient orbs
- Glassmorphism cards with backdrop blur, soft borders, and premium shadows
- Modern typography using **Poppins** across all weights
- Smooth micro-animations: card entrances, option reveals, correct/wrong pulses, grade circle reveal
- Fully responsive — optimized for desktop, tablet, and mobile
- Accessible focus states and `prefers-reduced-motion` support

### 🏠 Home / Setup Screen
- Player name input with live validation
- Category selector — **15 categories**
- Difficulty selector — Easy / Medium / Hard
- Question count selector — 5 / 10 / 15 / 20
- Live stats: total categories, total questions, personal best score

### 🎯 Quiz Engine
- **300+ hand-crafted questions** across 15 categories (20 per category)
- Questions and answer options are **randomized** every run (Fisher–Yates shuffle)
- 4-option multiple choice with instant visual feedback
- Correct answers highlight **green**, incorrect selections highlight **red**
- All options disable immediately after a selection is made
- Category and difficulty badges shown throughout the quiz
- Live progress bar and "Question X of Y" counter
- Live running score display

### ⏱️ Timer System
- 30-second animated circular countdown per question
- Color escalates from purple → amber (≤10s) → red with pulse (≤5s)
- Automatically advances to the next question when time runs out
- Timer resets cleanly on every new question

### 🏆 Results & Scoring
- Final score (e.g. `8 / 10`)
- Percentage score
- Letter grade: **A+, A, B, C, D, F**
- Player name, category, and difficulty summary
- Personal **High Score** per category + difficulty combination, saved in `localStorage`
- "New High Score!" celebration banner when a record is broken
- Full **Answer Review** panel showing every question, your answer, and the correct answer
- **Play Again** button to reset and start a new quiz instantly

---

## 🛠️ Technologies Used

| Technology       | Purpose                                   |
|------------------|--------------------------------------------|
| HTML5            | Semantic structure & accessibility          |
| CSS3             | Glassmorphism UI, gradients, animations, responsive layout |
| JavaScript (ES6) | App logic, quiz engine, DOM manipulation    |
| Local Storage API| Persisting high scores between sessions     |
| Google Fonts     | Poppins typeface                            |

No frameworks or external UI libraries (React, Vue, Angular, Bootstrap, jQuery) are used — this project is 100% vanilla.

---

## 📁 Folder Structure

```
QuizVerse/
│
├── index.html          # App markup — Home, Quiz, and Result screens
├── style.css            # Complete stylesheet — gradients, glassmorphism, animations, responsive rules
├── script.js             # Single JS file — question bank (300+ questions) + full app logic
├── README.md             # Project documentation
│
└── assets/
    ├── images/           # Reserved for future image assets
    ├── icons/             # Reserved for future custom icon assets
    └── sounds/            # Reserved for future sound-effect assets
```

> **Note:** All 300+ quiz questions live inside `script.js` in a single `QUESTION_BANK` object, as required — no separate `questions.js` file is used.

---

## 🚀 Installation

No build tools, package managers, or dependencies are required.

1. **Download or clone** the project folder:
   ```bash
   git clone https://github.com/your-username/QuizVerse.git
   cd QuizVerse
   ```

2. **Open `index.html`** directly in any modern browser:
   - Double-click `index.html`, **or**
   - Right-click → "Open with" → your browser, **or**
   - Use a local dev server (recommended for the best experience with fonts/assets):
     ```bash
     # Using VS Code Live Server extension
     Right-click index.html → "Open with Live Server"

     # Or using Python
     python3 -m http.server 8000
     # then visit http://localhost:8000
     ```

3. **Start playing!** Enter your name, pick a category, difficulty, and question count, and hit **Start Quiz**.

---

## 📸 Screenshots

> Add your own screenshots here after running the app locally.

| Home Screen | Quiz Screen | Result Screen |
|-------------|-------------|----------------|
| `assets/images/home-screenshot.png` | `assets/images/quiz-screenshot.png` | `assets/images/result-screenshot.png` |

---

## 🔮 Future Improvements

- 🔊 Sound effects for correct/incorrect answers and timer warnings (`assets/sounds/`)
- 🌗 Light/Dark theme toggle
- 🌐 Multiplayer / real-time leaderboard mode
- 📊 Detailed analytics dashboard (accuracy by category, average time per question)
- 🧩 Custom quiz builder — let users submit their own questions
- 🗂️ Question difficulty auto-balancing based on player performance
- 🌍 Multi-language support
- 💾 Cloud sync for high scores (account-based, via a backend service)
- ♿ Enhanced screen-reader support and full keyboard navigation for quiz options
- 🏅 Achievement badges and streak tracking

---

## 📄 License

This project is open-source and available for personal or educational use.

---

**Built with 💜 using pure HTML, CSS & JavaScript.**
