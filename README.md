# Mission Control — AI Study Resource Organizer

A fully self-contained, single-file web application for Indian competitive exam preparation. Built with HTML, CSS, and Vanilla JS — no build step, no dependencies, no backend.

![Mission Control](https://img.shields.io/badge/version-3.0-blue) ![License](https://img.shields.io/badge/license-MIT-green) ![Claude AI](https://img.shields.io/badge/powered%20by-Claude%20AI-brightgreen)

---

## Features

### Personalised Onboarding
- First-time setup wizard (3 steps): pick a resource → pick your branch/subject → enter your name
- Supports all major Indian exams: JEE, NEET, NDA, Engineering (B.Tech/M.Tech), Medical, GATE, UPSC, MBA
- For Engineering: choose B.Tech or M.Tech, then drill down to the specific branch
- Setup saved to `localStorage` — never shown again after first time

### My Resources Dashboard (Personal Home)
- Personalised greeting with your name and chosen resource
- **Chapter tiles** for your selected branch — all topics with HIGH / MED / LOW priority indicators
- **3 quick-access cards**: Chapter Notes, PYQs, YouTube — click to jump directly
- **Starred Chapters** panel — bookmarked chapters across all subjects
- **Starred Resources** panel — resources you've starred
- **Explore Other Resources** — collapsible section to access all other exams

### Exam Detail Pages
- Full subject breakdown for all 8 exams
- Topic-level weight indicators (HIGH / MED / LOW)
- One-click navigation into any subject

### Subject Resource Pages (3 tabs per subject)
- **Chapter Notes** — accordion per chapter with curated study material links, source labels, and direct open links
- **Chapterwise PYQs** — year-wise question paper cards with download links
- **YouTube Lectures** — curated playlist cards with channel, topic, and duration info

### Chapter Star System
- Star any chapter with a ★ button inside the Notes accordion
- Filter chapters by "STARRED" to see only bookmarked ones
- Stars persist across sessions via `localStorage`

### Resource Star System
- Star any resource card from the home grid
- Click the **STARRED** counter in the header to filter the grid to starred-only
- Star button available on all inner pages (exam detail, branch detail, subject detail)

### Engineering Degree Chooser
- B.Tech: 8 branches including **Electrical Engineering** and **Electrical & Instrumentation Engineering**
- M.Tech: 6 specialisations (CSE, VLSI, Power Systems, Structural, Manufacturing, Data Science & AI)
- Each branch has full topic coverage, curated notes, PYQs, and YouTube resources

### Claude AI Integration
- **Chat assistant** on every view — context-aware (knows your current exam/subject)
- **AI Autofill** — paste a URL and Claude fills in title, category, tags, summary
- **Per-card AI summarise** — Claude generates a 1-2 sentence summary for any resource card
- **Deep Dive analysis** — study plan, gap detection, chapter prioritisation, timeline check
- **Exam tips panel** — strategy, books, 3-month schedule, mistakes to avoid, mock test strategy

---

## Exams Covered

| Exam | Subjects | Notes | PYQs | YouTube |
|------|----------|-------|------|---------|
| JEE | Physics, Chemistry, Maths | ✅ Full | ✅ Full | ✅ Full |
| NEET | Biology, Physics, Chemistry | ✅ Full | ✅ Full | ✅ Full |
| NDA | Maths, English, GK | ✅ Fallback | ✅ | ✅ |
| Engineering (B.Tech) | 8 Branches incl. EE & EI | ✅ EE + EI Full | ✅ | ✅ |
| Engineering (M.Tech) | 6 Specialisations | ✅ Fallback | ✅ | ✅ |
| Medical | MBBS Years 1-5 | ✅ Fallback | ✅ | ✅ |
| GATE | General Aptitude, Engg Math, Core | ✅ Fallback | ✅ | ✅ |
| UPSC | Prelims GS1, CSAT, Mains GS, Optional | ✅ Fallback | ✅ | ✅ |
| MBA | QA, VARC, DILR | ✅ Fallback | ✅ | ✅ |

---

## Setup & Usage

### Run Locally
```bash
git clone https://github.com/YOUR_USERNAME/mission-control.git
cd mission-control
# Open index.html in any modern browser — no server needed
open index.html
```

### Deploy to GitHub Pages
1. Fork or push this repo to GitHub
2. Go to **Settings → Pages**
3. Set source to **main branch / root**
4. Your app will be live at `https://YOUR_USERNAME.github.io/mission-control`

### Claude AI (API Key)
The app calls the Anthropic API directly from the browser. In the Claude.ai environment the API key is handled automatically. If you deploy this yourself:

1. Open `index.html`
2. Find the line:
   ```js
   const API = 'https://api.anthropic.com/v1/messages';
   ```
3. Add your API key to the fetch headers:
   ```js
   headers: {
     'Content-Type': 'application/json',
     'x-api-key': 'YOUR_API_KEY_HERE',
     'anthropic-version': '2023-06-01'
   }
   ```

> ⚠️ Never commit your API key to a public repo. Use an environment variable or a backend proxy in production.

---

## Tech Stack

- **HTML5** — Single file, no frameworks
- **CSS3** — Custom properties, grid, flexbox, animations
- **Vanilla JS** — No build tools, no bundler
- **Fonts** — Share Tech Mono + Syne (Google Fonts)
- **Storage** — `localStorage` for resources, stars, chapter stars, onboarding profile
- **AI** — Anthropic Claude API (`claude-sonnet-4-20250514`)

---

## Project Structure

```
mission-control/
├── index.html          # Entire application (HTML + CSS + JS)
├── README.md           # This file
├── LICENSE             # MIT License
└── .gitignore          # Standard web .gitignore
```

---

## Keyboard Shortcuts

| Key | Action |
|-----|--------|
| `N` | Open "Add Resource" modal (on home/explore screen) |
| `Escape` | Close modal / go back one level |

---

## LocalStorage Keys

| Key | Contents |
|-----|----------|
| `mctl_v7` | All saved resource cards |
| `mctl_onboard_v1` | Onboarding profile (name, exam, branch) |
| `mctl_ch_stars_v1` | Starred chapters map |

---

## Contributing

Pull requests welcome. For major changes, open an issue first.

1. Fork the repo
2. Create a branch: `git checkout -b feature/your-feature`
3. Commit: `git commit -m 'Add your feature'`
4. Push: `git push origin feature/your-feature`
5. Open a Pull Request

---

## License

MIT © 2025
