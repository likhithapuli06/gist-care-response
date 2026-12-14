# 🏫 GIST CARE & RESPONSE
### Campus Emergency Assistance & Incident Response Platform

**GIST CARE & RESPONSE** is a web-based campus emergency assistance and incident response platform designed for Geethanjali Institute of Science and Technology (GIST). It provides a centralized system for reporting emergencies, tracking incidents, accessing first-aid guidance, locating emergency facilities, and coordinating responses between students, faculty, security personnel, and administrators.

The platform aims to improve campus safety through real-time SOS alerts, incident reporting, emergency navigation, and centralized incident monitoring.

---

## 🚨 Problem Statement

During campus emergencies, delays in communication and response can lead to serious consequences.

Existing systems often face challenges such as:
- Delayed emergency communication.
- Fragmented helpline information.
- Lack of real-time incident tracking.
- Difficulty locating emergency facilities.
- Lack of a unified monitoring system for campus security administrators.

GIST CARE & RESPONSE addresses these challenges through a centralized digital emergency response platform.

## 🎯 Objectives

- Develop an intuitive SOS reporting portal with incident categories.
- Map campus emergency routes with fallback mapping capability.
- Provide instant first-aid guides and emergency helplines.
- Enable real-time incident monitoring and tracking.
- Improve communication between students, security personnel, and administrators.

## ✨ Key Features

### 1. SOS Emergency Reporting
- Quick emergency reporting.
- Incident category selection.
- Location-based incident reporting.
- Instant notification to administrators.

### 2. Campus Emergency Navigation
- Campus location mapping.
- Emergency route assistance.
- Google Maps integration.
- Fallback mapping support.

### 3. First-Aid Guidance
- Quick access to basic first-aid instructions.
- Emergency guidance for different situations.

### 4. Emergency Helplines
- Centralized emergency contact information.
- Easy access to important helpline numbers.

### 5. Admin Control Room
- Centralized incident monitoring dashboard.
- View reported emergencies.
- Monitor incident status.
- Manage and review incident reports.

### 6. Real-Time Updates
- Server-Sent Events (SSE) for live incident updates.
- Real-time communication between the application and admin dashboard.

---

## 🛠️ Technologies Used

| Category | Technologies |
|---|---|
| Frontend | React.js, TypeScript, Vite |
| Styling | Tailwind CSS |
| Backend | Bun Runtime, Hono |
| APIs | Google Maps API, Google Places API |
| Real-Time Communication | Server-Sent Events (SSE) |
| State Management | React Hooks, Custom Hooks |
| Data Storage | Local JSON Storage |
| Development Tools | VS Code, Git, GitHub |

## 🏗️ System Architecture

The platform follows a modular architecture consisting of four major components:

**1. User Interface / Client Layer**
- SOS Portal
- Campus Route Mapping
- Helplines
- First-Aid Guidance

**2. State and Routing Layer**
- Incident state management.
- Real-time event streaming.
- Campus routing and mapping state.

**3. Backend Server Layer**
- Event stream broadcasting.
- Secure incident image handling.
- Incident management.

**4. Persistent Data Layer**
- Incident data storage.
- Campus location cache.
- JSON-based data management.

## 🔄 Methodology / Workflow

The platform follows a simple emergency response workflow:

1. **User SOS Trigger:** A student selects an emergency type and submits the incident location.
2. **SSE Live Broadcast:** The incident is broadcast to administrators through Server-Sent Events.
3. **Routing and Triage:** Administrators receive the mapped incident and review the emergency.
4. **Action and First Aid:** Administrators dispatch assistance and provide first-aid guidance.
5. **Case Resolution:** The incident is marked as resolved and maintained in the incident history.

## 📸 Project Screenshots

### SOS Portal
<!-- Add your SOS Portal screenshot here -->
![SOS Portal](screenshots/sos-portal.png)

### Admin Control Room
<!-- Add your Admin Control Room screenshot here -->
![Admin Control Room](screenshots/admin-control-room.png)

### Emergency Helplines
<!-- Add your Helplines screenshot here -->
![Emergency Helplines](screenshots/helplines.png)

## 📊 Results and Output

- SOS alerts are broadcast through the Server-Sent Events (SSE) mechanism.
- Campus navigation provides emergency route assistance with fallback mapping support.
- Administrators can monitor and manage reported incidents through a centralized dashboard.
- The platform aims to reduce campus emergency response delays through improved communication and coordination.

## 🎓 Applications

- Educational institutions and university campuses.
- Hostels and residential facilities.
- Sports facilities and public venues.
- Industrial technology parks.
- Large campus environments requiring centralized emergency management.

## 🔮 Future Scope

- SMS and push notification support with Twilio integration.
- AI-assisted triage and emergency prioritization.
- Automated incident categorization.
- Wearable IoT panic buttons.
- Offline-first Progressive Web App (PWA) support.

## 👩‍💻 Team Members

**Project Expo – Geethanjali Institute of Science and Technology (GIST)**

- Team Member 1 – Name (Roll Number)
- Team Member 2 – Name (Roll Number)
- Team Member 3 – Name (Roll Number)

## 🏁 Conclusion

GIST CARE & RESPONSE provides a unified, user-friendly campus emergency assistance platform that bridges the gap between emergency reporting, incident monitoring, and response coordination.

By integrating real-time communication, emergency navigation, and centralized administration, the platform aims to create a safer and more responsive campus environment.

---

**Developed as a Project Expo project at GIST.**

⭐ If you find this project useful, consider giving it a star!