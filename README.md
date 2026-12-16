<div align="center">
  <img src="assets/favicon.svg" alt="" width="64" height="64">
  <h1>NetSprint</h1>
  <p><strong>A focused study lab for computer networks.</strong></p>
  <p>Learn the layers. Trace the packet. Walk into the exam ready.</p>
  <p><a href="https://networking-study-cof93w1rq-sarthakdahibhatemicrosoft-star.vercel.app/"><strong>Open the live app →</strong></a></p>
</div>

---

NetSprint is a small, responsive, browser-based revision app for computer networks. It turns high-yield concepts into short lessons and active-recall practice—without accounts, a build step, or a dependency install.

## What you can study

- **Learn:** eight concise topic guides, from layered models and subnetting to DNS, transport protocols, TLS, and troubleshooting.
- **Flashcards:** 12 question-and-answer cards with a mastered-card tracker.
- **Practice quiz:** 12 multiple-choice questions with immediate explanations and a saved best score.
- **Quick reference:** common ports, address types, protocol sequences, and subnetting reminders.
- **Exam-eve checklist:** a simple plan for reviewing the key ideas.

## Run it locally

No setup is required. Open `index.html` in a modern browser, or serve this folder with any static file server.

```powershell
python -m http.server 8000
```

Then visit `http://localhost:8000`.

## Progress and privacy

NetSprint stores reviewed topics, mastered cards, checklist items, and the best quiz score in the browser's `localStorage`. That data stays in that browser on that device; there are no accounts, analytics, or server-side profiles. Clearing browser storage will clear saved progress.

## Deploy

The app is static HTML, CSS, and JavaScript. Vercel deploys the project root without a framework preset or build command. This repository is connected to Vercel: pushes to `main` trigger production deployments, and pull requests can receive preview deployments.

## Project structure

```text
.
├── .gitignore
├── assets/
│   └── favicon.svg
├── index.html
└── README.md
```

## Contributing

Improvements are welcome. Keep the app dependency-free, mobile-friendly, and accessible; verify networking explanations against reliable course material before changing them.

## Learning note

NetSprint is a revision aid, not a substitute for your course syllabus or instructor's materials. Protocol details and conventions can vary by context—check the expected terminology for your exam.
