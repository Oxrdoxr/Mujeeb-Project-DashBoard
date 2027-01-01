# MUJEEB | AutoRescue
### IoT-Based Vehicle Emergency Detection & Response System

**An academic engineering project exploring automated vehicle accident detection, emergency communication, and real-time incident monitoring.**

## 📖 Project Overview

**MUJEEB (AutoRescue)** is an IoT-based emergency response prototype designed to detect potential vehicle accidents and automatically notify emergency contacts.

The project addresses a critical challenge: delays in reporting vehicle accidents, particularly when drivers are unconscious, unable to request assistance, or traveling through areas with limited internet connectivity.

MUJEEB combines embedded hardware, sensor-based detection, GSM communication, and a cloud-connected monitoring dashboard.

The system was developed as a Computer Science graduation project at **Qassim University (2024–2025)**.

## 🎯 The Problem

Traditional emergency reporting often depends on someone manually contacting emergency services.

This creates challenges when:

- A driver cannot request assistance after an accident.
- An incident occurs in a remote location.
- Internet connectivity is unavailable.
- Emergency responders lack immediate incident information.
- Incident tracking and response coordination are fragmented.

MUJEEB explores how embedded systems and automated communication can help address these limitations.

## 💡 Proposed Solution

MUJEEB was designed around three main components.

### 1. Vehicle Detection Device

An Arduino-based embedded prototype monitors sensor readings to identify potential collision events.

The device uses motion sensors to detect abnormal movement and triggers an audible warning when a predefined threshold is exceeded.

A cancellation button allows the user to stop an alert when no emergency has occurred.

### 2. Emergency Communication

A SIM800L GSM module enables the device to send SMS alerts to predefined contacts.

This approach does not require mobile internet or Wi-Fi, although it still depends on cellular network availability.

GPS-based location tracking was included in the hardware design but was not fully operational during prototype testing.

### 3. Emergency Monitoring Dashboard

A React-based dashboard provides an interface for monitoring reported incidents.

It uses Firebase Realtime Database to synchronize incident information and Leaflet to visualize locations on an interactive map.

The dashboard supports incident filtering, detailed views, and response status updates.

## 🏗️ System Architecture

MUJEEB follows a layered system design.

**Device Layer**
- Arduino microcontroller
- Motion sensors
- GSM communication module
- GPS module
- Buzzer and cancellation button

**Communication Layer**
- GSM-based SMS notifications
- Cellular communication

**Platform Layer**
- Firebase Realtime Database
- Incident data management
- Real-time synchronization

**Application Layer**
- Emergency monitoring dashboard
- Interactive map
- Incident status management

The broader architecture also considers future integration with mobile applications and official emergency response platforms.

These integrations are part of the proposed system design and should not be interpreted as completed production integrations.

## 🛠️ Technology Stack

### Embedded Hardware
- Arduino Mega
- MPU6050 Accelerometer & Gyroscope
- SIM800L GSM Module
- GPS Module
- Buzzer
- Push Button
- Breadboard

### Embedded Programming
- Arduino IDE
- C/C++

### Web Development
- React.js
- JavaScript
- CSS
- React Router

### Database & Visualization
- Firebase Realtime Database
- Leaflet.js
- React Leaflet

### System Design
- System Architecture Diagrams
- Data Flow Diagrams (DFD)
- Sequence Diagrams
- Activity Diagrams
- State Diagrams
- Use Case Diagrams

## ✅ Implemented Features

### Hardware Prototype

The prototype demonstrated:

- Motion-based collision detection.
- Sensor threshold evaluation.
- Audible alerts through a buzzer.
- Manual cancellation of potential false alerts.
- GSM-based SMS notification.
- Modular hardware testing.

### Emergency Dashboard

The implemented dashboard includes:

- Login and signup interface flows.
- Incident status cards.
- Incident lists categorized by response status.
- Incident details and status controls.
- Firebase Realtime Database integration.
- Interactive incident map using Leaflet.
- Dynamic incident filtering.
- Responsive interface components.

**Authentication limitation:** The current dashboard includes interface-level authentication flows rather than a completed production authentication system.

## 🧪 Testing & Evaluation

Testing was conducted using simulated emergency scenarios and manually generated incident records.

### Hardware Testing

Individual hardware components were tested before evaluating their combined behavior.

The tests included:

- Minor movement that should not trigger an alert.
- Simulated strong impacts.
- GSM alert transmission.
- Buzzer activation.
- Manual alert cancellation.

The prototype demonstrated collision-triggered alerts and SMS communication under the tested conditions.

### Dashboard Testing

The dashboard was evaluated through:

- Manual functional testing.
- Incident creation and status updates.
- Firebase data synchronization.
- Map marker rendering.
- Incident filtering.
- Navigation testing.
- Interface responsiveness checks.

Testing was performed in a local development environment using simulated incident data.

## ⚠️ Known Limitations

### GPS Reliability

Although a GPS module was included in the prototype, unstable satellite signal reception prevented full activation and validation of GPS-based location tracking.

Reliable location acquisition remains an area for future development.

### Cellular Network Dependency

GSM-based alerts do not require mobile internet, but SMS delivery still depends on cellular network availability and signal quality.

### Prototype Scope

MUJEEB is an academic prototype, not a certified or deployed emergency response product.

The mobile application was represented through interface prototypes rather than a fully implemented mobile application.

Government platform integrations, including identity verification through official services, were proposed for future development and were not implemented as live production integrations.

## 📁 Repository Structure

The repository contains the implemented emergency monitoring dashboard.

| Directory / File | Description |
|---|---|
| `src/` | React application source code |
| `src/components/` | Dashboard components |
| `src/pages/` | Login and signup interfaces |
| `src/firebase/` | Firebase configuration |
| `src/styles/` | Application styling |
| `public/` | Public application assets |
| `package.json` | Project dependencies and scripts |
| `README.md` | Project documentation |

The complete academic project also includes embedded hardware development and system design documentation.

The hardware implementation and broader system architecture are documented in the graduation report.

## 🚀 Running the Dashboard

### Prerequisites

- Node.js
- npm
- Firebase project configuration

### Installation

**1. Clone the repository**

    git clone https://github.com/Oxrdoxr/Mujeeb-Project-DashBoard.git

**2. Navigate to the project directory**

    cd Mujeeb-Project-DashBoard

**3. Install dependencies**

    npm install

**4. Configure Firebase**

Review the Firebase configuration in:

`src/firebase/firebaseConfig.js`

Use the appropriate Firebase project settings and ensure that database access rules are configured securely.

**5. Start the application**

    npm start

The React development server will start locally.

**Note:** Running the dashboard does not automatically reproduce the physical Arduino prototype or connect it to a real emergency service.

## 👩‍💻 My Contributions

**Ohoud Ahmad Ibnalshaykh**  
*Project Concept Originator & Graduation Project Leader*

As the originator of the MUJEEB concept and a principal contributor to its development, my responsibilities included:

### Concept Development & Research
- Proposed the original project idea.
- Investigated challenges in vehicle emergency detection and reporting.
- Conducted literature reviews and analyzed related systems.
- Contributed to defining the project scope and technical requirements.

### System Analysis & Architecture
- Developed and reviewed system architecture and behavioral diagrams.
- Refined system models through discussions with the academic supervisor.
- Contributed to defining the relationships between embedded hardware, communication services, and monitoring interfaces.

### Hardware Prototyping & Testing
- Participated in selecting and preparing Arduino hardware and supporting components.
- Contributed to hardware assembly and sensor testing.
- Investigated GPS module reliability issues encountered during development.
- Supported prototype troubleshooting and technical evaluation.

### Software Development
- Contributed to the development of the emergency monitoring dashboard.
- Worked with React, Firebase, and interactive incident visualization.
- Supported the integration of incident data into the dashboard workflow.

### Technical Leadership & Documentation
- Coordinated project development activities.
- Prepared and reviewed technical documentation.
- Developed literature review content and references.
- Collaborated with the academic supervisor to review system design decisions.

MUJEEB was developed collaboratively, with team members contributing to different aspects of the system.

## 🎓 Academic Context

**Project:** MUJEEB (AutoRescue)  
**Program:** Bachelor of Science in Computer Science  
**University:** Qassim University  
**Academic Year:** 2024–2025  
**Supervisor:** Dr. Boulbaba Abdelrazek Ben Ammar

### Project Team
- Ohoud Ahmad Ibnalshaykh
- Seham Sulaiman Al-Anizi
- Amani Moaybid Alharbi
- Raseel Abdulaziz Al Tuwaijri

## 📄 Project Documentation

The complete graduation report contains:

1. Introduction and problem definition.
2. Literature review and related systems.
3. Requirements analysis.
4. System architecture and design diagrams.
5. Hardware and software implementation.
6. Testing procedures and results.
7. Conclusions and future improvements.

**Document:** `Mujeeb_Proposal.pdf`

## 🔮 Future Improvements

Potential enhancements include:

- Improving GPS signal acquisition and reliability.
- Expanding collision detection accuracy through sensor calibration.
- Implementing additional fire and smoke detection capabilities.
- Strengthening dashboard authentication and access control.
- Developing the complete mobile application.
- Introducing secure integrations with authorized emergency services.
- Improving alert delivery and failure handling.
- Evaluating AI-assisted incident classification as a future research direction.

## 🌟 Project Significance

MUJEEB demonstrates how software engineering, embedded systems, and structured system design can be combined to address a real-world safety challenge.

The project provided practical experience in:

- End-to-end system analysis and design.
- Embedded hardware prototyping.
- IoT communication.
- Real-time data integration.
- Web application development.
- Requirements engineering.
- Technical research and documentation.
- Testing and troubleshooting.
- Collaborative project leadership.

The project also highlights the importance of validating technical assumptions through practical experimentation, particularly when working with physical components and communication technologies.

## Disclaimer

MUJEEB is an academic proof-of-concept developed for educational and research purposes.

It is not a certified vehicle safety device or an operational emergency dispatch service. Its functionality and reliability have not been validated for safety-critical real-world deployment.
