# Software Components — ClassPulse

**Author:** Mahasin Hamood  

ClassPulse keeps UI, domain rules, and external composed tools cleanly separated so we can swap between offline demo mode and cloud APIs without rewriting the app.

```mermaid
flowchart TB
    subgraph UI["Presentation (Mobile + Desktop)"]
        SUI["Student Mobile View"]
        LUI["Lecturer Dashboard"]
    end

    subgraph Services["Domain Services"]
        ATT["AttendanceService + PhotoCounter + SpreadsheetExporter"]
        INT["PollService + CommentService"]
        VID["VideoSummarizer"]
        HWR["RepoParser + HomeworkReviewer"]
    end

    subgraph External["Composed Tools & Storage"]
        DB[("Firestore / LocalStorage")]
        CV["YOLOv8 / TF.js COCO-SSD"]
        LLM["Gemini / Whisper API"]
        GH["GitHub REST API"]
        XLS["SheetJS / CSV"]
    end

    SUI --> ATT
    SUI --> INT
    SUI --> HWR
    LUI --> ATT
    LUI --> INT
    LUI --> VID
    LUI --> HWR

    ATT --> DB
    ATT --> CV
    ATT --> XLS
    INT --> DB
    VID --> LLM
    HWR --> GH
    HWR --> LLM
```

## Component Summary
1. **Web UI Shell (`AppController`):** Responsive HTML5 + Tailwind UI with instant Lecturer/Student role switching.
2. **Attendance Engine (`AttendanceService`, `PhotoCounter`, `SpreadsheetExporter`):** Handles session codes, idempotent check-in, [YOLOv8](https://docs.ultralytics.com/guides/object-counting) / [TF.js COCO-SSD](https://github.com/tensorflow/tfjs-models/blob/master/coco-ssd/README.md) counting + manual pin fixes, reconciliation, and [SheetJS](https://www.npmjs.com/package/xlsx)/CSV export.
3. **Live Interaction (`PollService`, `CommentService`):** Fast poll creation/voting and upvoted comment board backed by [Firestore](https://firebase.google.com/docs/firestore/query-data/listen) / `localStorage`.
4. **Video ML (`VideoSummarizer`):** Summarizes Zoom/Meet lectures via [Gemini API](https://aistudio.google.com/docs/video-understanding) / [Whisper](https://developers.openai.com/api/docs/guides/speech-to-text) with a course glossary.
5. **Homework Review (`RepoParser`, `HomeworkReviewer`):** Normalizes links, reads repos via [GitHub REST API](https://docs.github.com/en/rest/repos/contents), and builds anonymized peer comparisons.
