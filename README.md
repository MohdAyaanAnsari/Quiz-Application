# Quiz App

An interactive **Quiz Application** built using **HTML5**, **Tailwind CSS**, and **JavaScript (ES6+)**. Fetches 10 random movie trivia questions from the [Open Trivia Database (OpenTDB)](https://opentdb.com/) API and delivers a clean quiz experience with real-time scoring and instant feedback.

- **Live Demo:** `https://mohdayaanansari.github.io/Quiz-Application/`
- **Repository:** `https://github.com/MohdAyaanAnsari/Quiz-Application`

---

## Screenshots

<img width="2560" height="1600" alt="Quiz App Home View" src="https://github.com/user-attachments/assets/e5b714cf-f58f-4d50-be03-539b4ec51a81" />
<img width="2560" height="1600" alt="Quiz App Question View" src="https://github.com/user-attachments/assets/f6c50a33-356c-45e8-a585-4110a97f2375" />
<img width="2560" height="1600" alt="Quiz App Results View" src="https://github.com/user-attachments/assets/e4e4c15b-909f-4d35-b6e7-6ec6d2b11df2" />

---

## Features

- Fetches 10 live questions from the **OpenTDB API** (Movies category)
- Multiple-choice questions with 4 shuffled options per question
- Click-based answer selection with option locking after one attempt
- Instant feedback — correct answers highlight **green**, wrong selections highlight **red**
- Live score tracker displayed on each question card
- Progress bar showing quiz completion
- Result screen with total score, correct, and wrong answer counts
- **Play Again** (fresh API fetch) and **Back to Home** navigation
- Loading screen while fetching questions
- Responsive layout for desktop and mobile

---

## Tech Stack

| Layer | Technology |
| :--- | :--- |
| Structure | HTML5 |
| Styling | Tailwind CSS (CDN) |
| Logic & API | JavaScript (ES6+) |
| Data Source | [Open Trivia Database (OpenTDB)](https://opentdb.com/) |

---

## Project Structure

```text
quiz-app/
├── index.html      # Main HTML file (Tailwind CDN, app root container)
├── script.js       # Quiz logic (API fetch, rendering, scoring, navigation)
└── README.md       # Project documentation
```

---

## API Reference

**Open Trivia Database (OpenTDB)**

```text
GET https://opentdb.com/api.php?amount=10&category=11&type=multiple
```

- `amount=10` — Fetches 10 questions
- `category=11` — Movies category
- `type=multiple` — Multiple-choice format

---

## How It Works

1. User lands on the **Home Screen** and clicks **PLAY**
2. A **loading screen** appears while questions are fetched from the OpenTDB API
3. Questions render one at a time with a **progress bar** and **live score**
4. On selecting an option:
   - The correct answer turns **green**
   - A wrong selection turns **red** while revealing the correct answer
   - All options are **disabled** to prevent multiple attempts
5. User clicks **Next Question** / **Finish Quiz** to proceed
6. The **Result screen** displays total score, correct answers, and wrong answers
7. User can click **Play Again** to start a new fetch or go **Back** to the home screen

---

## Author

**Mohd Ayaan Ansari**  
