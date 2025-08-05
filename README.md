# LMS Quiz Management System – UML Model

## Overview
This UML class diagram models the **Quiz module** of an LMS platform.  
It covers question authoring, versioning, quiz composition, student submissions, and extensibility for future question types.

---

## Key Design Decisions

### 1. Question Authoring & Versioning
- `Question` – represents a logical question entity (e.g., “What is Java?”).
- `QuestionVersion` – ensures immutability. Once a question version is published, it is frozen, and new changes create a new version.
- `QuestionContent` – holds the actual question text, type, and optional `MediaReference`.
- `QuestionStatus` (enum) – supports lifecycle: `draft`, `active`, `flagged`, `archived`.

### 2. Hierarchical Organization
- `QuestionCategory` – allows hierarchical grouping via `parentCategoryId`, supporting folder-like structures.

### 3. Question Reuse
- `QuestionInstance` – a reusable reference of a question, allowing inclusion in multiple quizzes.

### 4. Quiz Composition & Delivery
- `Quiz` – top-level entity with status, time limit, and metadata.
- `QuizQuestion` – defines the ordering of `QuestionInstance`s within a quiz.

### 5. Student Submissions & Answers
- `Submission` – represents a student’s attempt.
- `Answer` – records the response per `QuestionInstance`, allowing automatic or manual scoring.

### 6. Media Handling
- `MediaReference` – decouples storage paths and metadata from the question itself, ensuring flexibility for different file types.

### 7. Supported Question Types
An enumeration `QuestionType` supports all required question formats:
- `SINGLE_CHOICE`
- `MULTIPLE_CHOICE`
- `MATCHING`
- `FILL_THE_GAPS`
- `ORDERING`
- `MARK_BAD_PARTS`
- `TEXT_LONG`
- `PRACTICAL_CODE`
- `FIX_THE_CODE`

This approach allows adding new question types in the future **without changing the core class structure**.

---

## Extensibility
- **New Question Types:** Add a new enum value and supporting rendering logic.
- **External Integrations:** `MediaReference` supports external storage (e.g., cloud buckets).
- **Multiple Attempts:** `Submission` and `Answer` allow tracking of multiple attempts per student.

---

## Notes
- The diagram is focused on **data structure** rather than application logic (which will be implemented via Spring Boot services).
- Entity relationships follow standard normalization, supporting long-term scalability.

---

## Deliverables
- `uml-diagram.puml` (PlantUML source)
- `uml-diagram.png` (rendered image)
- `README.md` (this file)


