# Technical Tools Report

**Author:** Mahasin Hamood  

Instead of building ML or sync engines from scratch, I tested practical tools against the real Ex2 course files (`courseid_130158_participants`, the lecture hall photos, the `01:33:52` Zoom summary doc, and the 54 `Intro2SE_Ex1` GitHub repos).

## 1. Photo Student Counting & Spreadsheet Export
- **[Ultralytics YOLOv8](https://docs.ultralytics.com/models/yolov8) / [Object Counting](https://docs.ultralytics.com/guides/object-counting):** Tested conceptually for server-side `person` detection. Front-row students are easy to catch (`conf >= 0.45`), while students in back rows partially hidden behind laptops need a lower threshold (`~0.35`).
- **[TensorFlow.js COCO-SSD](https://github.com/tensorflow/tfjs-models/blob/master/coco-ssd/README.md):** Best fit for a zero-backend browser demo because it runs locally without uploading student photos to an external server.
- **Facial Recognition (Rejected):** Too fragile across classroom angles/lighting, bad for privacy, and overkill for KISS.
- **[SheetJS (`xlsx`)](https://www.npmjs.com/package/xlsx) + UTF-8 CSV:** Generates downloadable `.csv` / `.xlsx` sheets directly in the browser. Adding a UTF-8 BOM (`\uFEFF`) is essential so Hebrew student names from `courseid_130158_participants` open cleanly in Excel.

**Real-Life Photo Note:** Because laptops block part of the back rows in the lecture hall photos, pure CV alone can miss 1–3 students. Pairing CV detection with a quick click-to-add/remove manual pin overlay solves this in seconds.

## 2. Live Polls & Comments
- **[Firebase Cloud Firestore](https://firebase.google.com/docs/firestore/query-data/listen)** (or **[Supabase Realtime](https://supabase.com/docs/guides/realtime)**): Both give instant WebSocket/listener updates (`onSnapshot` / Postgres Changes) without writing a custom Socket.io backend. For the offline-safe classroom demo, I used in-memory state + `localStorage`.

## 3. Lecture Video Summary
- **Baseline (Zoom Auto-Summary):** Tested on `Example: Class by zoom)` (`01:33:52`). Zoom mistranscribed the lecturer's name ("בז" / "Bez"), mixed Ex2 and Ex4 together, and gave zero delivery feedback.
- **[Google Gemini API (Video Understanding)](https://aistudio.google.com/docs/video-understanding) & [OpenAI Whisper API](https://developers.openai.com/api/docs/guides/speech-to-text):** Gemini handles audio + slides together natively; Whisper (`$0.006/min`) is a solid fallback for bilingual Hebrew/English audio if split under its 25 MB limit. Passing a small course glossary (`Boaz Ben-Moshe`, `SRS`, `SoW`, `KISS`) fixes the naming errors.

## 4. Homework Review & Peer Comparison
- **[GitHub REST API](https://docs.github.com/en/rest/repos/contents) + LLM:** Fetches `README.md` and repo structure without cloning untrusted student code locally.
- **Real-Life Repo Sheet Catch:** Looking at the actual `Intro2SE_Ex1` Google Sheet (54 rows), students submitted messy URLs ending in `.git`, `/tree/main`, or `/blob/main/START_HERE.md`. So the parser has to normalize URLs to `owner/repo` before calling the API.
