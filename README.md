# 3D Campus – Smart Campus Navigation and Management System

**CS50x 2026 – Final Project**

**Author:** Smita Ravindra Patil
**GitHub:** [smitapatil54](https://github.com/smitapatil54)
**edX:** smitapatil54
**Location:** Panvel, Navi Mumbai, Maharashtra, India

**Video Demo:** [Watch 3D Campus – CS50x Final Project](https://youtu.be/fZjX-q9hH9k)

**Live Application:** [3D Campus](https://3d-campus-pi.vercel.app/)
**GitHub Repository:** [ar-campus](https://github.com/smitapatil54/ar-campus)

---

## 1. Project Overview

Finding classrooms, laboratories, faculty rooms, and event venues in a large college campus can be challenging, particularly for newly admitted students and visitors. Navigating unfamiliar buildings and accessing essential campus information can consume valuable time and affect everyday academic activities.

**3D Campus** is a web-based Smart Campus Navigation and Management System designed to make campus exploration and daily campus activities more convenient.

The application combines interactive 3D campus visualization, guided navigation, academic information, attendance management, and campus facility monitoring within a single platform.

It provides three role-based workspaces:

- **Student:** Access academic information, campus navigation, assignments, and attendance.
- **Faculty:** Manage lectures, classroom activities, assignments, and attendance.
- **Administrator:** Monitor campus activities, users, attendance, events, and facilities.

The primary objective is to improve campus accessibility, simplify navigation, and provide a centralized interface for essential campus services.

## 2. Key Features

### 2.1 Student Dashboard

The Student Dashboard provides a personalized overview of daily academic activities and campus services.

- **Personalized Dashboard:** Displays upcoming lectures, subjects, faculty details, classroom information, attendance percentage, pending assignments, and canteen crowd information.
- **3D and AR Navigation:** Provides an interactive 3D campus environment and guided directional navigation to selected destinations.
- **Guide Me There:** Offers quick navigation to the classroom of the student's next scheduled lecture.
- **Study Focus:** Highlights pending assignments and approaching deadlines.
- **Campus AI:** Provides an assistant interface for campus-related queries about lectures, attendance, assignments, and facilities.
- **Rooms and Facilities:** Helps users locate classrooms, laboratories, the library, placement cell, IT lab, AI lab, and canteen.
- **Academic Services:** Provides access to timetables, attendance, assignments, events, and notices.
- **Canteen Crowd Monitoring:** Displays crowd-level information to help students plan their breaks.
- **Audio-Based Guidance:** Includes audio guidance functionality to support accessible navigation.
- **Personalization:** Provides Sky and Rose interface themes.

### 2.2 Faculty Dashboard

The Faculty Workspace focuses on teaching activities and classroom management.

- Personalized welcome message and upcoming lecture information.
- Daily lecture, student attendance, and assignment summaries.
- Classroom navigation and timetable access.
- Attendance interface displaying student roll numbers, names, location status, distance, and attendance information.
- Classroom location verification with Inside and Outside status.
- Start Lecture and End Lecture controls.
- Assignment creation and management.
- Access to campus events, notices, facilities, canteen information, and Campus AI.

The attendance interface combines simulated location-based classroom information with faculty verification, demonstrating an additional verification step for classroom attendance.

### 2.3 Administrator Dashboard

The Administrator Workspace provides a centralized view of campus activities and management information.

- **Campus Overview:** Displays campus activity and system information.
- **User Management:** Provides student and faculty information, including roles and account status.
- **Faculty Monitoring:** Provides interfaces for reviewing faculty activity and attendance information.
- **Classroom Monitoring:** Displays classroom availability and related information.
- **Attendance Monitor:** Provides an overview of attendance information across subjects and classrooms.
- **Event Management:** Provides interfaces to create and manage campus events.
- **Notice Management:** Supports publishing important campus announcements.
- **Campus Facilities:** Provides access to campus facility and monitoring information.

### 2.4 Smart Canteen Crowd Management

During peak college hours, students may spend considerable time waiting in canteen queues.

3D Campus includes a crowd-awareness interface that displays canteen crowd levels and suggests waiting for a less crowded period. This feature demonstrates how campus information can help students plan their breaks more efficiently.

## 3. Technologies Used

| Technology | Purpose |
|---|---|
| React.js | Frontend development and component-based UI |
| JavaScript | Application logic and interactivity |
| HTML5 | Application structure |
| CSS3 | Styling and responsive presentation |
| Three.js | 3D graphics and visualization |
| React Three Fiber | React-based 3D rendering |
| @react-three/drei | Supporting 3D components and utilities |
| Lucide React | Interface icons |
| Vite | Development server and build tool |

## 4. Project Structure

The project is organized into the following main files and directories:

- `src/App.jsx` – Main application component containing role-based dashboards, interfaces, and major application workflows.
- `src/Campus3D.jsx` – Handles the 3D campus environment, visualization, and navigation-related functionality.
- `src/App.css` – Application-specific styling.
- `src/index.css` – Global styles and base presentation.
- `src/main.jsx` – React application entry point.
- `src/assets/` – Supporting images and visual assets.
- `package.json` – Project dependencies and configuration.

## 5. Design and Implementation Approach

React was selected to build a component-based application with separate experiences for Students, Faculty, and Administrators.

Three.js and React Three Fiber were used to develop the interactive 3D campus environment. The dashboard interfaces organize academic information and campus services so users can access important features conveniently.

The application also demonstrates a combination of automated interface logic and human verification. For example, the attendance interface displays simulated classroom location information while retaining faculty confirmation as an additional verification step.

## 6. Prototype Scope and Limitations

3D Campus is a functional demonstration prototype.

Some timetable entries, attendance records, assignments, events, user information, and canteen crowd values use predefined or hardcoded demonstration data.

Location information and attendance verification are simulated to demonstrate the intended workflow. The application does not represent a fully deployed college-wide positioning or attendance infrastructure.

Production deployment would require integration with institutional systems, reliable location services, backend data management, and live campus information sources.

## 7. Installation and Execution

To run the project locally, follow these steps:

**Prerequisites**
- Node.js and npm
- Git

**Step 1: Clone the repository**

```bash
git clone https://github.com/smitapatil54/ar-campus.git
```

**Step 2: Navigate to the project directory**

```bash
cd ar-campus
```

**Step 3: Install dependencies**

```bash
npm install
```

**Step 4: Start the development server**

```bash
npm run dev
```

**Step 5: Open the application**

Open the local development URL displayed in the terminal, usually:

```text
http://localhost:5173
```

## 8. AI Assistance Acknowledgement

ChatGPT was used as a supporting tool for limited coding assistance during development. The project concept, problem identification, feature planning, and overall design direction were developed by the author. AI assistance was used to support selected development tasks, while the author reviewed and worked on the project implementation.

## 9. Conclusion

3D Campus demonstrates how interactive 3D visualization and centralized campus services can contribute to a smarter and more accessible college environment.

By combining campus navigation, academic services, attendance interfaces, canteen crowd awareness, and role-based management dashboards, the project aims to simplify everyday campus activities for students, faculty members, and administrators.
