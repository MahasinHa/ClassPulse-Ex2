# Main Use Cases (Client Stories)

**Author:** Mahasin Hamood  

## UC-1: Attendance Check-In & Photo Verification (Main Feature)
*Story: "As a lecturer, I want students to check in on their phones in seconds, verify the headcount with one room photo, and export a spreadsheet."*

- **Happy Case:** Lecturer starts session (`SE-4821`). 27 students check in on their phones. Lecturer runs CV count on the classroom photo → 26 detected. `|27 - 26| <= 2` → marked `VERIFIED`. Lecturer clicks **Export CSV** and opens it in Excel.
- **Edge Case 1 (Proxy Check-In):** 30 students checked in, only 24 in photo (`+6` delta) → system flags `OVER_REPORTED` and prompts lecturer to rotate the code or spot-check.
- **Edge Case 2 (Back-Row Occlusion):** Laptops hide 3 students in the back row → lecturer taps those 3 seats on the photo overlay (`+3` manual pins) and the count balances.
- **Edge Case 3 (Duplicate Tap):** Student taps **Check In** twice → system replies *"Already checked in"* without incrementing the count.
- **Edge Case 4 (Guest / Unlisted Email):** Email not in `courseid_130158_participants` → saved as `UNLISTED_PENDING` for lecturer approval.

## UC-2: Live & Offline Comments
*Story: "As a student, I want to ask a question without interrupting the lecture, anonymously if needed."*

- **Happy Case:** Student picks `Question`, checks `Anonymous`, and submits. Peers upvote it so it floats to the top; lecturer answers it and clicks **Mark Answered**.
- **Edge Case:** Empty messages are blocked; comments sent after class are tagged `OFFLINE`.

## UC-3: On-the-Spot KISS Poll
*Story: "As a lecturer, I want to run a 15-second comprehension check mid-lecture."*

- **Happy Case:** Lecturer enters question + 3 options and launches. Students tap once on mobile; live percentage bars update immediately. Lecturer clicks **Close Poll**.
- **Edge Case:** Duplicate votes from the same email and votes after poll close are blocked.

## UC-4: ML Lecture Video Summary
*Story: "As a lecturer, I want a clean 1-minute recap of my 90-minute recording without Zoom's transcription errors."*

- **Happy Case:** Lecturer loads the recording/transcript. System applies the course glossary (fixing `"בז"`/`"Bez"` → `Boaz Ben-Moshe`), outputs 4 timestamped topics, splits action items, and shows WPM + audio clarity.
- **Edge Case:** Large recordings are chunked by audio before summarization.

## UC-5: LLM Homework Review & Peer Comparison
*Story: "As a student and lecturer, I want rubric feedback on GitHub repos plus anonymized comparison to the rest of the class."*

- **Happy Case:** System loads `Intro2SE_Ex1` repos, scores each on 5 criteria, lists strengths/improvements, and plots a bar chart against the 54-student median.
- **Edge Case:** `RepoParser` strips `.git`, `/tree/main`, and `/blob/main/START_HERE.md` from messy student links; `404`/private repos are flagged `INACCESSIBLE_OR_EMPTY` without crashing the batch.
