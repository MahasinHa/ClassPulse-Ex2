# Conclusion & Results — ClassPulse (Ex2)

**Author:** Mahasin Hamood  

## What Was Built
Working solo, I designed the full architecture for **ClassPulse** and composed a single-file, mobile-friendly demo (`demo/index.html`) covering all five features:
- **Attendance + Photo Count:** Phone check-in reconciled against a classroom photo count with manual pin fixes and UTF-8 CSV export (no ID# stored).
- **Comments & KISS Polls:** Fast in-class feedback with anonymous posting, upvotes, and 15-second live polls.
- **ML Video Summary:** Compared against the real `01:33:52` Zoom summary (`Example: Class by zoom)`), showing how a course glossary fixes transcription errors and adds WPM/clarity metrics.
- **LLM Homework Review:** Tested URL normalization and rubric comparison against real `Intro2SE_Ex1` GitHub submissions.

## Vibe Coding vs. Find & Compose — What I Learned
- **Find & Compose wins for heavy lifting:** Tools like [YOLOv8](https://docs.ultralytics.com/models/yolov8) / [TF.js COCO-SSD](https://github.com/tensorflow/tfjs-models/blob/master/coco-ssd/README.md), [SheetJS](https://www.npmjs.com/package/xlsx), [Firestore](https://firebase.google.com/docs/firestore/query-data/listen), [Gemini Video API](https://aistudio.google.com/docs/video-understanding), and [GitHub REST API](https://docs.github.com/en/rest/repos/contents) solve hard problems reliably out of the box.
- **Vibe Coding works best as glue — after design:** Using AI to build the UI and state wiring was fast, but only because the edge cases (proxy check-ins, back-row laptop occlusion, messy `.git` / `/tree/main` URLs, and no ID# privacy) were defined first in the SRS and UML diagrams.

## Next Steps (If Moving to Production)
1. Hook `StateStore` up to live Firebase Firestore for multi-device classroom sync.
2. Run YOLOv8 on a small FastAPI backend for higher recall on distant back rows.
3. Connect the GitHub REST + Gemini APIs behind a serverless function for batch homework grading.
