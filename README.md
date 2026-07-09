# InternGrow_App_Development
Smart Flashcard Quiz App
Recall is a single-page flashcard study app with a built-in analytics dashboard. Create flashcards, organize them by topic, quiz yourself with a 3D flip-card interface, and track your progress with weekly score trends, topic mastery, and a daily study streak — all in one self-contained HTML file.
Features
Flashcard management — add, edit, and delete cards, each assigned to a topic (with the option to create new topics on the fly)
Study mode — 3D flip-card animation to reveal the answer, Next/Previous navigation, shuffle, and a progress bar
Self-graded quizzing — mark each card "Got it" or "Missed" to log performance and auto-advance to the next card
Keyboard shortcuts — Space to flip, ←/→ to navigate, 1/2 to rate a card
Topic filtering — filter the study session and library by topic via quick-select chips
Performance dashboard
Weekly line chart of accuracy % and cards reviewed (via Chart.js)
Topic mastery breakdown with per-topic progress bars
Summary stats: total cards, cards mastered, average accuracy, study time
Daily study streak tracker — current streak, best streak, and a 28-day activity grid
Card library — searchable grid view of all cards with mastery indicators
Session stats — live correct/missed/accuracy counter and session timer
Toast notifications and an inline confirm prompt for destructive actions
Persistent storage — all data is saved to the browser's localStorage; a demo dataset seeds the app on first run
Tech stack
HTML5 + vanilla JavaScript (no framework)
Tailwind CSS via CDN, with custom CSS for the flip-card, glassmorphism panels, and animations
Chart.js for the weekly score trend chart
Font Awesome for icons
Google Fonts: Fraunces (display) + Plus Jakarta Sans (body)
Browser localStorage for persistence — no backend or build step required
Getting started
Save the file as index.html
Open it in any modern browser (internet connection needed for the CDN assets)
No installation, dependencies, or build tools required.
How it works
Cards, topics, streak data, and weekly scores are stored as a single JSON object in localStorage.
Grading a card updates that day's entry in the weekly dataset and recalculates the streak (consecutive days with at least one graded card).
The dashboard and library re-render live from the same state object, so changes made while studying are reflected immediately in the analytics.
