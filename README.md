# ClassPulse — KISS Classroom Teaching Tool (Ex2)

**Course:** Introduction to Software Engineering (OOP / OOD — `130158`), Ariel University  
**Author:** Mahasin Hamood (`mahasin1220@gmail.com`)  
**Lecturer:** Prof. Boaz Ben-Moshe
 **Live Demo:** https://mahasinha.github.io/ClassPulse-Ex2/demo/

## The Problem
Managing a live lecture with Moodle, Zoom, Google Forms, and Excel tabs at the same time slows the class down. Attendance takes too long (or students check in for absent friends), students rarely interrupt to ask questions, Zoom's auto-summary garbles Hebrew/English terms, and grading 50+ GitHub repos by hand is slow.

## Scope & KISS Approach
**ClassPulse** is a lightweight, phone-friendly web tool built around **KISS** — only designing what can actually be built from existing tools and demoed live in 10 minutes:

1. **Attendance + Photo Count (Main Feature):** Quick phone check-in using a session code (no ID# stored), compared against a person-detection count from a classroom photo, with 1-click CSV export.
2. **Comments & Suggestions:** Live or offline student feed with anonymous posting, upvotes, and "Answered" toggle.
3. **KISS Polls:** 15-second 1-question polls with live percentages.
4. **ML Lecture Summary:** Short structured summary + delivery stats (WPM, clarity) instead of noisy Zoom recaps.
5. **LLM Homework Review:** Rubric-based feedback on student GitHub repos + anonymized class median comparison.

**Out of Scope:** No Moodle, Zoom API, or מידע אישי integration, and no facial recognition.

## Repository Map (Ex2 To-Do)
| To-Do | File | What's Inside |
| :--- | :--- | :--- |
| #1 Problem & Scope | `README.md` | Problem, KISS scope, and demo run steps |
| #3 Tools Report | [`docs/01_technical_tools_report.md`](docs/01_technical_tools_report.md) | Real tests on CV, export, realtime DB, video ML, GitHub API |
| #4 SoW | [`docs/02_sow.md`](docs/02_sow.md) | Scope, milestones, risks, acceptance criteria |
| #5 SRS | [`docs/03_srs.md`](docs/03_srs.md) | Functional requirements, NFRs, attendance edge cases |
| #6 Use Cases | [`docs/04_use_cases.md`](docs/04_use_cases.md) | Client stories with Happy Case & Edge Cases |
| #7 Components | [`docs/05_software_components.md`](docs/05_software_components.md) | Modular architecture diagram & component breakdown |
| #8 UML Diagrams | [`docs/06_class_and_sequence_diagrams.md`](docs/06_class_and_sequence_diagrams.md) | Low-level Class & Sequence diagrams (Mermaid) |
| #9 Testing | [`docs/07_testing_strategy.md`](docs/07_testing_strategy.md) | Class-mapped unit, edge-case, CV, and demo tests |
| #10–11 Demo | [`demo/index.html`](demo/index.html) | Self-contained demo web app (mobile + desktop) |
| #12 Conclusion | [`docs/08_conclusion.md`](docs/08_conclusion.md) | Results and Vibe Coding vs. Compose reflection |

## Quick Start
Open the [Live Demo](https://mahasinha.github.io/ClassPulse-Ex2/demo/) (or [`demo/index.html`](demo/index.html) locally) and use the top-right toggle to switch between **Lecturer View** and **Student Mobile**.
