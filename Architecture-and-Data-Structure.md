# Data Models

This document defines the core data resources required for the application.  
Each model represents a primary database collection and its responsibility within the system.

---

## 1. User Model (`users` collection)

**Single Source of Truth** for each student account.

### Fields

| Field | Type | Description |
|------|------|-------------|
| `googleId` | String | Unique identifier returned from Google OAuth |
| `email` | String | Unique email used for identification and communication |
| `firstName` | String | User’s name |
| `lastName` | String | User’s last name|
| `settings` | Object | Container for personalization settings |
| `settings.darkMode` | Boolean | UI theme preference (Default: `false`) |
| `stats` | Object | Object for stats and analytics (optional)|
| `lastLogin` | Date | Timestamp of most recent login |

---

## 2. Course Model (`courses` collection)

The **Course** model for adding all courses by year/semester/course name - flashcards will need this information.

### Fields

| Field | Type | Description |
|------|------|-------------|
| `userId` | ObjectId | User ID|
| `courseCode` | String | Course code (e.g., `INFO-5139`) |
| `courseName` | String | Full course name|
| `semester` | String | Academic term (`Winter`, `Fall`, `Summer`) |
| `year` | Number | Academic year (e.g., `2026`) |
| `colorTag` | String | Hex color used for UI course labeling (optional)|
| `createdAt` | Date | Timestamp of course creation |

---

## 3. Flashcard Model (`flashcards` collection)

The **Flashcard** model stores individual study cards tied to a specific course.

Each flashcard exists as its **own document** rather than being embedded in an array. This structure improves query performance, scalability, and supports adaptive learning features such as spaced repetition and difficulty tracking.

### Fields

| Field | Type | Description |
|------|------|-------------|
| `userId` | ObjectId | Reference to the owner of the flashcard |
| `courseId` | ObjectId | Reference to the associated Course |
| `question` | String | Prompt shown to the student |
| `answer` | String | The answer to the prompt |
| `timesViewed` | Number | Total number of review attempts |
| `lastReviewed` | Date | Most recent review timestamp |
| `successRate` | Number | Percentage of correct responses |
| `createdAt` | Date | Timestamp of flashcard creation |
| `updatedAt` | Date | Timestamp of last modification |

---

## 4. Assignment Model (`assignments` collection)
Individual tasks mapped as events in the Calendar component.

| Field | Type | Description |
| :--- | :--- | :--- |
| `userId` | ObjectId | Reference to the owner. |
| `courseId` | ObjectId | Reference to the associated course. |
| `title` | String | Descriptive name of the assignment. |
| `dueDate` | Date | Maps to the `start` property in FullCalendar. |
| `status` | String | Workflow state (e.g., `Pending`, `Completed`). |

---

## 5. Meeting Model (`meetings` collection)
Time-bound events used to populate the calendar grid.

| Field | Type | Description |
| :--- | :--- | :--- |
| `userId` | ObjectId | Reference to the owner. |
| `courseId` | ObjectId | Reference to the associated course. |
| `title` | String | Event name (e.g., `Lecture`, `Lab`). |
| `startTime` | Date | ISO string representing event start. |
| `endTime` | Date | ISO string representing event end. |
| `isRecurring` | Boolean | Determines if event repeats weekly. |
| `daysOfWeek` | Array | Integer array for recurrence (e.g., `[1, 3]` = Mon/Wed). |

---

### Notes

- Each document represents **one flashcard**.
- `courseId` links the card to its academic context.
- `userId` ensures ownership and enables secure querying.
- Performance fields (`timesViewed`, `successRate`, etc.) support adaptive study logic.

---

### Adaptive Learning Logic

- Incorrect answers shoudl increase review frequency  
- Low `successRate` flags difficult cards  
- `lastReviewed` prevents over-reviewing mastered cards  

These metrics allow the system to dynamically surface weaker knowledge areas during review sessions.

---

## Relationship Overview

User (1) ──── (Many) Courses - 
Course (1) ──── (Many) Flashcard Sets - 
Flashcard Set (1) ──── (Many) Flashcards