# 3D Campus – Smart Campus Navigation and Management System

#### CS50x 2026 – Final Project

**Author:** Smita Ravindra Patil
**GitHub:** smitapatil54
**edX:** smitapatil54
**Location:** Panvel, Navi Mumbai, Maharashtra, India

#### Video Demo
[Add your YouTube Unlisted Video URL here]

## 1. Project Description

Finding a classroom, laboratory, faculty room, or event venue in a large college campus can be challenging, especially for newly admitted students and visitors. Even senior students sometimes struggle to locate unfamiliar buildings or event locations. As a result, students may arrive late for lectures, miss campus events, or waste valuable time searching for places.

**3D Campus** is a smart campus web application designed to address these everyday problems. It combines interactive 3D campus visualization, guided navigation, academic information, attendance management, and campus facility monitoring in one platform.

The application provides three role-based experiences: Student, Faculty, and Administrator. Its goal is to make campus navigation easier, improve access to academic information, and help users manage their time more efficiently.

## 2. Student Dashboard

The Student Dashboard provides a personalized overview of daily campus activities.

- **Personalized Dashboard:** Displays the student's next lecture, subject, faculty, classroom, attendance percentage, pending assignments, and canteen crowd information.
- **3D and AR Navigation:** Allows students to select a destination, explore the 3D campus, and access guided navigation with directional instructions such as left and right turns.
- **Guide Me There:** Provides a quick way to navigate to the next lecture's classroom from the dashboard.
- **Study Focus:** Displays reminders about pending assignments and encourages students to complete tasks with approaching deadlines first.
- **Campus AI:** Provides a campus assistant interface for questions about lectures, attendance, assignments, and facilities.
- **Rooms and Facilities:** Helps users locate classrooms, laboratories, the library, placement cell, IT lab, AI lab, and canteen.
- **Academic Services:** Provides access to weekly timetables, attendance, assignments, events, and notices.
- **Canteen Crowd Monitoring:** Displays crowd-level information and suggests waiting for a less crowded period to reduce unnecessary queues.
- **Accessibility:** Includes audio-based guidance to make navigation more accessible to visually impaired users.
- **Personalization:** Provides Sky and Rose interface themes.

## 3. Faculty Dashboard

The Faculty Workspace focuses on daily teaching activities and classroom management.

- Personalized welcome message and upcoming lecture details.
- Classroom navigation and timetable access.
- Daily lecture, student attendance, and assignment summaries.
- Attendance management with student roll number, name, location status, distance, and attendance information.
- Classroom location verification with Inside and Outside confirmation.
- Start Lecture and End Lecture controls.
- Assignment creation and assignment management.
- Access to events, notices, facilities, canteen information, and Campus AI.

The attendance interface combines location-based classroom checking with faculty verification. This is intended to help reduce proxy attendance while keeping the faculty member involved in confirming classroom presence.

## 4. Administrator Dashboard

The Administrator Workspace provides a campus-wide monitoring and management interface.

- **Campus Overview:** Displays campus activity and system information.
- **User Management:** Provides student and faculty information with role and account status.
- **Faculty Monitoring:** Helps administrators review faculty activity and attendance information.
- **Classroom Monitoring:** Provides classroom availability and related campus information.
- **Attendance Monitor:** Displays attendance-related information across subjects and classrooms.
- **Event Management:** Provides interfaces to create and manage campus events.
- **Notices:** Helps administrators publish important campus announcements.
- **Campus Facilities:** Provides access to campus facility and monitoring information.

## 5. Smart Canteen Crowd Management

Canteen crowd management is an important part of this project. During busy college hours, students often spend considerable time waiting in queues. 3D Campus displays crowd-level information and recommends waiting for a less crowded period. This can help students plan their breaks better and use their available time more productively.

## 6. Technologies Used

- React.js and JavaScript
- HTML5 and CSS3
- Three.js
- React Three Fiber
- @react-three/drei
- Lucide React
- Vite

## 7. Project Files

- `src/App.jsx`: Main application component containing the role-based dashboards, application interfaces, and major interactive workflows.
- `src/Campus3D.jsx`: Responsible for the 3D campus environment, visualization, and navigation-related 3D functionality.
- `src/App.css`: Application-specific styles.
- `src/index.css`: Global styles and base presentation.
- `src/main.jsx`: React application entry point.
- `src/assets/`: Supporting visual assets.
- `package.json`: Project dependencies and scripts.

## 8. Design and Implementation Choices

React was selected to organize the application into reusable components and provide separate experiences for different user roles. Three.js and React Three Fiber were used to create an interactive 3D campus environment. The dashboard layout keeps important information such as lectures, attendance, assignments, and navigation easily accessible.

The project also combines automated logic with human verification where appropriate. For example, the attendance interface uses distance and classroom location information, while faculty confirmation provides an additional verification step.

## 9. Prototype Scope

3D Campus is a functional demonstration prototype. Some timetable entries, attendance records, assignments, events, user information, and canteen crowd values use predefined or hardcoded demonstration data. Attendance includes simulated location information and faculty verification. The project demonstrates the intended workflows rather than a fully deployed college-wide attendance or positioning infrastructure. Production use would require integration with institutional systems, reliable location services, and live data sources.

## 10. Installation and Execution

To run the project locally:

1. Clone the repository:

   `git clone https://github.com/smitapatil54/ar-campus.git`

2. Enter the project directory:

   `cd ar-campus`

3. Install dependencies:

   `npm install`

4. Start the development server:

   `npm run dev`

5. Open the local development URL displayed in the terminal.

## 11. AI Assistance Acknowledgement

ChatGPT was used for limited coding assistance during development. The project idea, problem identification, feature planning, and overall design direction were developed by the author. AI assistance was used as a supporting tool, and relevant AI-assisted code is acknowledged in source-code comments where applicable.

## Conclusion

3D Campus aims to make college campuses easier to navigate and everyday campus activities more convenient. By bringing together 3D navigation, attendance verification, canteen crowd awareness, academic services, and campus administration, it demonstrates how technology can contribute to a smarter and more accessible campus experience.

#### Project Links

- Live Application: https://3d-campus-pi.vercel.app/
- GitHub Repository: https://github.com/smitapatil54/ar-campus
