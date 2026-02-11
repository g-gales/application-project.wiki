# Welcome to the StudentPowerup | Project Wiki

### Navigation
[Features & Pages](Features-and-Pages) | [Technology Stack](Technology-Stack) | [Architecture & Data Structure](Architecture-and-Data-Structure)

---

## Product Vision
**StudentPowerup** is a responsive MERN application designed to bridge the gap between academic productivity and mental wellness. Unlike traditional planners, StudentPowerup proactively monitors cognitive load to prevent student burnout.

---

## Technology

### Architecture & Rendering
* **Client-Side Rendering (CSR):**
* **Routing:** **React-Router**
* **Styling:** Native **CSS**

### State Management
* **Global UI State (Context API):** Manages application-wide settings including:
    * Sidebar toggle (On/Off)
    * Dark theme toggle (On/Off)
* **Local & Remote State:** Managed via **Axios** and **Mongoose** for direct DB manipulation. Data structures handled locally include:
    * Course Collections (Year/Semester/Class hierarchy)
    * Flashcard Objects (Collection/Card ID)
    * Real-time Pomodoro Timers
    * Daily Wellness & Burnout tracking metrics

### Integrated Tools & Services
| Category | Technology |
| :--- | :--- |
| **Authentication** | [@react-oauth/google](https://www.npmjs.com/package/@react-oauth/google) |
| **Database** | [Mongoose](https://mongoosejs.com/) (ODM for MongoDB Atlas) |
| **API Communication** | [Axios](https://axios-http.com/) (Fetching and Interceptors) |
| **Server** | [Node.js](https://nodejs.org/)** & **[Express.js](https://expressjs.com/) |
| **Session Security** | [JSON Web Tokens (JWT)](https://jwt.io/) (For persistent login state and protected routing) |
| **UI Components** | [React Icons](https://react-icons.github.io/react-icons/) & [React Hot Toast](https://react-hot-toast.com/)|
| **Date Logic** | [date-fns](https://www.npmjs.com/package/date-fns) |
| **Calendar Integration** | [react-calendar](https://www.npmjs.com/package/react-calendar) or [FullCalendar](https://fullcalendar.io/) |

---

*Created By Grayson Gales, Melissa Langille and Petr Raisigl for INFO-5139 (Group 4)*