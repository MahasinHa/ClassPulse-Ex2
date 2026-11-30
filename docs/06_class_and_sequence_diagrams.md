# Low-Level Class Diagrams & Sequence Diagrams — ClassPulse

**Author:** Mahasin Hamood  
**Date:** November 2026  

All diagrams below use **Mermaid** syntax so they render natively inside GitHub and VS Code without external image dependencies.

---

## 1. Low-Level UML Class Diagram

```mermaid
classDiagram
    class User {
        <<abstract>>
        +String email
        +String firstName
        +String lastName
        +String role
        +getFullName() String
    }

    class Student {
        +int groupNumber
        +checkIn(sessionCode: String) AttendanceRecord
        +vote(pollId: String, optionId: String) boolean
        +postComment(text: String, category: String, anonymous: boolean) Comment
    }

    class Lecturer {
        +startSession(title: String) LectureSession
        +uploadClassPhoto(imageBlob: Blob) PhotoAnalysisResult
        +createPoll(question: String, options: List~String~) Poll
        +exportAttendance(sessionId: String, format: String) File
    }

    User <|-- Student
    User <|-- Lecturer

    class LectureSession {
        +String sessionId
        +String title
        +Date sessionDate
        +String joinCode
        +boolean isActive
        +int tolerance
        +rotateCode() String
        +close() void
    }

    class AttendanceRecord {
        +String recordId
        +String sessionId
        +String studentEmail
        +String status
        +DateTime checkedInAt
        +String source
    }

    class PhotoAnalysisResult {
        +String imageId
        +int detectedCount
        +int manualAdjustment
        +List~BoundingBox~ boxes
        +float confidenceThreshold
        +getFinalCount() int
    }

    class BoundingBox {
        +float x
        +float y
        +float w
        +float h
        +float confidence
        +boolean isManual
    }

    class AttendanceService {
        -StateStore store
        -PhotoCounter photoCounter
        -SpreadsheetExporter exporter
        +checkInStudent(sessionId: String, email: String, code: String) AttendanceRecord
        +reconcile(sessionId: String, photoResult: PhotoAnalysisResult) ReconciliationReport
        +approveUnlisted(recordId: String) void
        +exportSession(sessionId: String, format: String) File
    }

    class PhotoCounter {
        +float defaultThreshold
        +detectStudents(image: Blob, threshold: float) PhotoAnalysisResult
        +addManualPin(result: PhotoAnalysisResult, x: float, y: float) PhotoAnalysisResult
        +removePin(result: PhotoAnalysisResult, boxIndex: int) PhotoAnalysisResult
    }

    class SpreadsheetExporter {
        +toCSV(records: List~AttendanceRecord~, summary: ReconciliationReport) String
        +toXLSX(records: List~AttendanceRecord~, summary: ReconciliationReport) Blob
    }

    class ReconciliationReport {
        +int checkedInCount
        +int photoCount
        +int delta
        +String verdict
        +String recommendation
    }

    class Poll {
        +String pollId
        +String question
        +List~PollOption~ options
        +boolean isOpen
        +Set~String~ votedEmails
        +addVote(email: String, optionId: String) boolean
        +getResults() Map~String, float~
    }

    class Comment {
        +String commentId
        +String sessionId
        +String authorEmail
        +boolean isAnonymous
        +String category
        +String text
        +int upvotes
        +boolean isAnswered
        +boolean isOffline
        +upvote() void
    }

    class PollService {
        +createPoll(sessionId: String, question: String, options: List~String~) Poll
        +castVote(pollId: String, email: String, optionId: String) boolean
        +closePoll(pollId: String) void
    }

    class CommentService {
        +submitComment(sessionId: String, email: String, text: String, category: String, anon: boolean) Comment
        +toggleUpvote(commentId: String) void
        +markAnswered(commentId: String) void
    }

    class VideoSummarizer {
        +List~String~ courseGlossary
        +summarize(mediaOrTranscript: String) VideoSummaryReport
        +computeDeliveryMetrics(transcript: String, durationSec: int) DeliveryMetrics
    }

    class VideoSummaryReport {
        +String title
        +String duration
        +List~String~ keyTopics
        +List~String~ lecturerActions
        +List~String~ studentActions
        +DeliveryMetrics metrics
    }

    class DeliveryMetrics {
        +int wordsPerMinute
        +float audioClarityScore
        +int fillerWordCount
        +String bilingualAccuracyNote
    }

    class RepoParser {
        +normalizeUrl(rawUrl: String) RepoIdentifier
        +fetchRepoSnapshot(id: RepoIdentifier) RepoSnapshot
    }

    class HomeworkReviewer {
        -RepoParser parser
        +reviewRepository(rawUrl: String, rubric: Rubric) HomeworkReview
        +compareWithCohort(review: HomeworkReview, cohort: List~HomeworkReview~) PeerComparison
    }

    class HomeworkReview {
        +String studentEmail
        +String repoUrl
        +Map~String, int~ rubricScores
        +int totalScore
        +List~String~ strengths
        +List~String~ improvements
    }

    LectureSession "1" *-- "*" AttendanceRecord
    PhotoAnalysisResult "1" *-- "*" BoundingBox
    AttendanceService --> PhotoCounter
    AttendanceService --> SpreadsheetExporter
    AttendanceService ..> ReconciliationReport
    PollService "1" --> "*" Poll
    CommentService "1" --> "*" Comment
    VideoSummarizer ..> VideoSummaryReport
    VideoSummaryReport *-- DeliveryMetrics
    HomeworkReviewer --> RepoParser
    HomeworkReviewer ..> HomeworkReview
```

---

## 2. Sequence Diagram 1 — Attendance Check-In, Photo Counting & Export (Main Feature)

```mermaid
sequenceDiagram
    actor Student
    actor Lecturer
    participant UI as Web UI (KISS)
    participant ATT as AttendanceService
    participant CV as PhotoCounter
    participant XLS as SpreadsheetExporter

    Lecturer->>UI: Start Lecture Session
    UI->>ATT: createSession("Lecture 5")
    ATT-->>UI: sessionId + joinCode ("SE-4821")

    Student->>UI: Enter email + "SE-4821" & tap Check In
    UI->>ATT: checkInStudent(sessionId, email, "SE-4821")
    alt Valid Code & First Check-In (Happy Case)
        ATT-->>UI: AttendanceRecord (PRESENT)
    else Duplicate Check-In (Edge Case)
        ATT-->>UI: Existing record ("Already checked in")
    else Unlisted Email (Edge Case)
        ATT-->>UI: AttendanceRecord (UNLISTED_PENDING)
    end

    Lecturer->>UI: Upload Classroom Photo
    UI->>CV: detectStudents(imageBlob, conf=0.35)
    CV-->>UI: PhotoAnalysisResult (photoCount=27, boxes[])
    opt Lecturer adjusts missed back-row student
        Lecturer->>UI: Tap missed student on photo
        UI->>CV: addManualPin(result, x, y)
        CV-->>UI: Updated photoCount=28
    end

    UI->>ATT: reconcile(sessionId, photoResult)
    alt |checkedIn - photoCount| <= tolerance
        ATT-->>UI: ReconciliationReport (VERIFIED)
    else checkedIn > photoCount + tolerance
        ATT-->>UI: ReconciliationReport (OVER_REPORTED warning)
    else checkedIn < photoCount - tolerance
        ATT-->>UI: ReconciliationReport (UNDER_REPORTED warning)
    end

    Lecturer->>UI: Click Export CSV / Excel
    UI->>ATT: exportSession(sessionId, "csv")
    ATT->>XLS: toCSV(records, report)
    XLS-->>UI: attendance_session_S1.csv download
```

---

## 3. Sequence Diagram 2 — Live KISS Poll & Student Comments

```mermaid
sequenceDiagram
    actor Lecturer
    actor Student
    participant UI as Web UI
    participant PS as PollService
    participant CS as CommentService

    Lecturer->>UI: Create Poll (question, options[])
    UI->>PS: createPoll(sessionId, question, options)
    PS-->>UI: Active Poll broadcast

    Student->>UI: Tap Option #2
    UI->>PS: castVote(pollId, studentEmail, opt2)
    alt First Vote
        PS-->>UI: Vote recorded + updated percentages
    else Duplicate Vote or Poll Closed
        PS-->>UI: Reject cleanly (no double count)
    end

    Student->>UI: Post Comment (category="Question", anonymous=true)
    UI->>CS: submitComment(sessionId, email, text, "Question", true)
    CS-->>UI: Comment rendered as "Anonymous Student"
    Lecturer->>UI: Click Mark Answered
    UI->>CS: markAnswered(commentId)
    CS-->>UI: Badge updated to "Answered"
```

---

## 4. Sequence Diagram 3 — ML Lecture Video Summarization

```mermaid
sequenceDiagram
    actor Lecturer
    participant UI as Web UI
    participant VS as VideoSummarizer
    participant LLM as Gemini / Whisper API

    Lecturer->>UI: Upload Zoom/Meet video or transcript
    UI->>VS: summarize(mediaOrTranscript)
    VS->>LLM: Transcribe & analyze with Course Glossary prompt
    LLM-->>VS: Structured Topics + Action Items + Raw Metrics
    VS->>VS: computeDeliveryMetrics(transcript, durationSec)
    VS-->>UI: VideoSummaryReport (Concise Summary + Delivery Insights)
```

---

## 5. Sequence Diagram 4 — LLM Homework Deep Review & Peer Comparison

```mermaid
sequenceDiagram
    actor Lecturer
    actor Student
    participant UI as Web UI
    participant HR as HomeworkReviewer
    participant RP as RepoParser
    participant GH as GitHub REST API
    participant LLM as LLM Rubric Evaluator

    Lecturer->>UI: Select / Submit Student GitHub Repo URL
    UI->>HR: reviewRepository(rawUrl, rubric)
    HR->>RP: normalizeUrl(rawUrl)
    RP->>GH: GET /repos/{owner}/{repo}/contents
    alt Accessible Public Repo
        GH-->>RP: File tree + README + Source files
        RP-->>HR: RepoSnapshot
        HR->>LLM: Evaluate against 5-dimension rubric
        LLM-->>HR: HomeworkReview (scores, strengths, improvements)
        HR->>HR: compareWithCohort(review, cohortReviews)
        HR-->>UI: Detailed Review + Anonymized Peer Benchmark
        Student->>UI: View Personal Feedback & Anonymized Percentile
    else Private / 404 Repo (Edge Case)
        GH-->>RP: 404 Not Found
        RP-->>HR: Error (INACCESSIBLE_OR_EMPTY)
        HR-->>UI: Flag repo cleanly without halting batch
    end
```
