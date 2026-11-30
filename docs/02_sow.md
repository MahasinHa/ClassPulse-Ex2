# Statement of Work (SoW) — ClassPulse

**Course:** Introduction to Software Engineering (`130158`), Ariel University  
**Client:** Prof. Boaz Ben-Moshe  
**Developer:** Mahasin Hamood (Solo Team)  

## 1. Goal
Design and demo **ClassPulse**, a simple smartphone-first web app for live lectures, focusing on verified attendance, quick student interaction, concise lecture summaries, and LLM homework reviews — without Moodle, Zoom, or מידע אישי integration.

## 2. Work Breakdown
| Phase | Deliverables | Done Criteria |
| :--- | :--- | :--- |
| **1. Setup & Tools** | `README.md`, Tools Report, SoW | Repo ready, real course files checked, tools tested |
| **2. Design & QA** | SRS, Use Cases, Components, UML Diagrams, Testing Strategy | All 5 features mapped from requirements to classes and tests |
| **3. Demo & Wrap-Up** | `demo/index.html`, Conclusion, 10-min live demo | Working offline-safe demo, CSV export verified, form submitted |

## 3. Scope Boundaries
- **In Scope:** Attendance check-in + photo headcount check + CSV export, live/offline comments, KISS polls, video summary comparison, GitHub homework review.
- **Out of Scope:** Institutional SSO/Moodle/Zoom APIs, storing student ID numbers (removed per Q&A #6), facial recognition, native iOS/Android builds.

## 4. Main Risks & Fixes
- **Back-row occlusion in photos:** Solved with confidence slider + click-to-add manual pins.
- **Messy GitHub links from students:** Solved with `RepoParser` URL normalization.
- **Classroom Wi-Fi drops during demo:** Solved by keeping `demo/index.html` 100% functional offline with pre-loaded course data.
