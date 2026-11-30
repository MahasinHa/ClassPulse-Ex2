# Testing Strategy — ClassPulse

**Author:** Mahasin Hamood  

Every test case below maps directly to the classes defined in `05_software_components.md` and `06_class_and_sequence_diagrams.md`.

## Class-Mapped Test Matrix

| Class | Test ID & Type | What We Verify |
| :--- | :--- | :--- |
| `LectureSession` | **T-SES-01** (Unit) | `rotateCode()` generates a fresh 6-char code; `close()` blocks further live check-ins. |
| `AttendanceService` | **T-ATT-01..05** (Unit + Edge) | Happy check-in records `PRESENT`; duplicate email check-in is idempotent; wrong code rejected; unknown email saved as `UNLISTED_PENDING`; `reconcile()` returns `VERIFIED` (`\|delta\|<=2`), `OVER_REPORTED`, or `UNDER_REPORTED`. |
| `PhotoCounter` | **T-CV-01..03** (Unit + Real Photo) | Bounding boxes stay normalized `[0,1]`; confidence slider filters boxes; `addManualPin()`/`removePin()` update count by `±1`; tested on real Ex2 lecture hall photo (`~26–28` students). |
| `SpreadsheetExporter` | **T-XLS-01** (Unit) | CSV includes UTF-8 BOM (for Hebrew names), proper quote escaping, and zero ID# columns. |
| `PollService` / `Poll` | **T-POL-01..03** (Unit) | Rejects `< 2` options; prevents double voting by same email; blocks votes after `closePoll()`. |
| `CommentService` | **T-COM-01..03** (Unit) | Blocks empty text; hides author name when `isAnonymous = true`; tags post-class comments as `OFFLINE`; sorts by `upvotes`. |
| `VideoSummarizer` | **T-VID-01..02** (Unit + Empirical) | Glossary fixes Zoom ASR errors (`Bez` → `Boaz Ben-Moshe`); guards against `durationSec = 0` (`NaN`). |
| `RepoParser` | **T-REP-01..02** (Unit) | Normalizes `.git`, `/tree/main`, and `/blob/main/START_HERE.md` (seen in `Intro2SE_Ex1` sheet) to `owner/repo`; rejects non-GitHub URLs cleanly. |
| `HomeworkReviewer` | **T-HW-01..02** (Integration) | Bounds rubric scores `[0, 100]`; masks peer names in Student View; marks `404` repos as `INACCESSIBLE_OR_EMPTY` without halting batch. |

## Pre-Demo Checklist
- [x] Mobile width (`375px`) has zero horizontal scroll.
- [x] Attendance Happy Case + Proxy (`OVER_REPORTED`) + CSV export verified in browser.
- [x] Live poll, anonymous comment, Zoom summary comparison, and `Intro2SE_Ex1` chart all render offline.
