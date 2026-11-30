# Software Requirements Specification (SRS) — ClassPulse

**Author:** Mahasin Hamood  

## 1. Users & Constraints
- **Lecturer:** Starts sessions, runs photo headcount, exports attendance CSV, launches polls, moderates comments, runs video summaries and homework reviews.
- **Student:** Checks in from phone (≤ 3 taps), votes in polls, posts live/offline comments, views personal + anonymized peer homework feedback.
- **Hard Constraints:** No Moodle/Zoom/מידע אישי integration; zero student ID# stored.

## 2. Functional Requirements

### Feature 1: Attendance & Photo Verification (Main Feature)
- **FR-1.1** Import roster CSV (`First, Last, Email, Group` — no ID#).
- **FR-1.2** Generate a rotating 6-character session join code (`SE-XXXX`).
- **FR-1.3** Student checks in via email + join code; duplicate check-ins are idempotent (no double count).
- **FR-1.4** Lecturer uploads/captures a classroom photo; CV detects students and displays bounding boxes + `photoCount`.
- **FR-1.5** Lecturer can click the photo to add/remove manual pins for missed or false-positive detections.
- **FR-1.6** Reconcile `checkedInCount` vs. `photoCount` (default tolerance `±2`):
  - `|delta| <= 2` → `VERIFIED` (Happy Case)
  - `checkedIn > photo + 2` → `OVER_REPORTED` (possible proxy check-in)
  - `checkedIn < photo - 2` → `UNDER_REPORTED` (missed check-ins or occluded seats)
  - Unknown email → `UNLISTED_PENDING` for lecturer approval.
- **FR-1.7** Export session attendance + reconciliation status as UTF-8 `.csv` / `.xlsx`.

### Feature 2: Comments & Suggestions
- **FR-2.1** Submit categorized feedback (`Question`, `Suggestion`, `Pace Feedback`) with an optional `Anonymous` toggle.
- **FR-2.2** Support `OFFLINE` tagging when posted outside active lecture hours.
- **FR-2.3** Support upvoting (auto-sorted descending) and lecturer `Mark Answered`.

### Feature 3: KISS Polls
- **FR-3.1** Create a poll (question + 2–5 options) in under 15 seconds.
- **FR-3.2** Allow one vote per student per poll; block votes once closed.
- **FR-3.3** Show live counts and percentages.

### Feature 4: ML Lecture Video Summary
- **FR-4.1** Accept a recorded lecture video or transcript (`.txt`/`.vtt`).
- **FR-4.2** Output a short (< 2 min read) summary: timestamped topics, Lecturer vs. Student action items, and delivery metrics (WPM, clarity, glossary fixes).

### Feature 5: LLM Homework Review
- **FR-5.1** Normalize GitHub URLs (`.git`, `/tree/main`, `/blob/...`) and fetch repo contents.
- **FR-5.2** Score against 5 rubric dimensions (`OOP`, `Code Quality`, `Docs`, `Testing`, `Completeness`) with strengths and concrete fixes.
- **FR-5.3** Compare against anonymized cohort median (masking peer names in Student View).

## 3. Non-Functional Requirements
- **NFR-1 (Mobile KISS):** Clean layout at `375px` width with no horizontal scroll.
- **NFR-2 (Speed):** Instant UI re-render on votes/comments; CSV export in `< 500ms`.
- **NFR-3 (Offline Demo):** Runs locally without internet via `localStorage` fallback.
- **NFR-4 (Privacy):** Zero ID# storage; anonymous comments hide author identity on student board.
