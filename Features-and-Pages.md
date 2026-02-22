# Features and Pages

The application follows a **Modular Single-Page Application (SPA)** architecture. All core features are rendered within a centralized `AppLayout` wrapper to ensure a consistent user experience and persistent navigation with a header and a sidebar. All child components to be rendered in a `main` section within the AppLayout.

---

## `AppLayout`
The `AppLayout` serves as the wrapper for the authenticated components, providing:
* **Sidebar/Navigation:** Quick access to all parts of the application.
* **Top Bar:** Theme Toggling (Light/Dark Mode) and User Profile live here.

## Pages & Feature Modules

### `Dashboard` (Overview)
* Visual overview of current workload and academic goals. 
* High-level view of upcoming high-stress weeks (Workload Heatmap).
* System-suggested focus areas based on upcoming deadlines.
* Wellness check-in for mood, stress, exercise, and recommendations.

### `Calendar` & Academic Planning
* View classes, meetings, and assignments in one place.
* Create, edit, and color-code courses to organize the workspace.
* Add assessments with due dates and estimated effort to plan across the semester.

### `Flashcards` & Active Recall
* Create and filter flashcard decks by subject, semester, or course.
* Smart logic that repeats difficult cards more frequently based on success rates.

### `Wellness` & Burnout Detection
* Track mood, stress, sleep, and focus patterns over time to recognize burnout.
* Receive risk-level calculations and alerts based on workload vs. wellness trends.

### `Study Tools` (Pomodoro)
* Structured timer to maintain deep work assigned to specific courses.
* View total study time accumulated per course to track actual effort.
* Optional mini Pomodoro component to keep a timer going in the header.