# 🚨 MUJEEB | AutoRescue
### IoT-Based Vehicle Emergency Detection & Response System

**An academic prototype exploring automated vehicle incident detection, GSM alerts, and real-time emergency monitoring.**

## Overview

MUJEEB (AutoRescue) is a Computer Science graduation project developed at Qassim University (2024–2025). The concept addresses delays in reporting vehicle accidents when occupants may be unable to request assistance. It combines embedded sensing, cellular alerts, and a web-based incident monitoring dashboard.

**Project scope:** This is an academic proof of concept, not a certified vehicle safety device or a deployed emergency dispatch service. The broader architecture includes planned features that were not fully implemented.

## Problem and Objectives

Manual emergency reporting can be delayed by injury, lack of witnesses, or limited connectivity. MUJEEB explores how a sensor-equipped vehicle device could detect a possible incident and communicate an alert.

The project objectives were to:
- Prototype sensor-based incident detection and alert cancellation.
- Explore GSM-based SMS notification without requiring mobile internet.
- Design a layered emergency response system architecture.
- Build a dashboard for viewing and updating incident records.
- Test hardware and software components, document limitations, and identify future improvements.

## System Architecture

Two complementary diagrams were created during system design. They represent **design models**, not a claim that every component was operational in the final prototype.

### 1. Layered System Architecture

![MUJEEB layered system architecture](docs/layered-architecture.png)

This diagram illustrates the proposed end-to-end relationships among:
- **Device layer:** Arduino-based hardware and sensors.
- **Communication layer:** GSM network and emergency payload delivery.
- **Platform layer:** Proposed cloud services, data storage, and mobile application.
- **User layer:** Vehicle owner and emergency contacts.
- **Service layer:** Emergency responders and potential response workflows.

**Design versus implementation:** Government API integration (including Absher), a complete mobile application, and direct emergency-service dispatch were part of the proposed architecture, not verified production integrations. The implemented dashboard uses Firebase Realtime Database; the diagram's broader platform/database components are conceptual.

### 2. Embedded System Architecture

![MUJEEB embedded system architecture](docs/embedded-architecture.png)

This diagram focuses on device-level logic: sensor input, Arduino processing, potential incident detection, alert triggering, and proposed GPS/GSM notification flow. It also includes temperature and smoke sensing in the wider design.

**Hardware design evolution:** Arduino Uno and Arduino Mega were used at different stages of prototyping. Some sensing capabilities were available through integrated sensor modules. The diagrams therefore reflect different design and testing stages rather than one identical final hardware configuration. Not every proposed sensor or connection was fully implemented and validated.

## Hardware Prototype

Components explored or used across development stages included:
- Arduino Uno and Arduino Mega
- MPU6050 accelerometer/gyroscope
- SIM800L GSM module
- GPS module
- Buzzer and cancellation push button
- Breadboard, wiring, and supporting modules
- Temperature and smoke sensing capabilities in the broader design

### Hardware Prototype Illustration

![MUJEEB hardware prototype concept](docs/mujeeb-hardware-concept.png)

*Conceptual hardware illustration generated with Microsoft Copilot. This image represents the components explored during development and is not a photograph of the actual MUJEEB prototype.*

### Prototype behavior

The prototype explored motion-based collision detection, threshold-based alerts, audible warnings, manual cancellation, and GSM SMS notifications. Tests included simulated movement and impact scenarios and individual component checks.

**GPS limitation:** Satellite signal reliability prevented full validation of GPS-based location acquisition. The diagrams' GPS-enabled alert path should be read as a design goal, not a fully demonstrated end-to-end capability.

## Emergency Monitoring Dashboard

This repository contains the React dashboard developed for the project.

### Implemented interface features
- Login and signup interface flows
- Incident status cards and incident lists
- Filtering by new, responding, and resolved status
- Incident detail views and status controls
- Map-based incident visualization with Leaflet
- Firebase Realtime Database integration for incident data

**Authentication note:** The current login/signup experience is UI-based and does not constitute completed Firebase Authentication.

### Dashboard technology
- React.js, React Router, JavaScript, CSS
- Firebase Realtime Database
- Leaflet and React Leaflet
- Create React App

## Testing and Known Limitations

The team performed hardware component testing and dashboard functional checks using simulated conditions and incident data.

| Area | Documented scope / limitation |
| --- | --- |
| Motion sensing | Explored impact thresholds and alert triggering in prototype tests. |
| GSM | Tested SMS alert communication under test conditions; cellular coverage remains necessary. |
| GPS | Location acquisition was not fully validated due to signal instability. |
| Dashboard | Tested incident display, filtering, status updates, and map visualization. |
| Mobile application | Proposed/interface-level work; not a completed production mobile app. |
| Government/emergency integrations | Architectural proposals only, not live integrations. |
| Real-world readiness | No safety certification or deployment validation. |

## My Contributions

**Ohoud Ahmad Ibnalshaykh | Concept Originator and Graduation Project Leader**

- Originated the MUJEEB project idea and helped define its problem, objectives, and requirements.
- Developed and refined system architecture and behavioral diagrams in consultation with the academic supervisor.
- Conducted literature review work, prepared references, and reviewed technical documentation.
- Participated extensively in hardware preparation, Arduino prototyping, sensor testing, and troubleshooting, including investigation of GPS reliability issues.
- Contributed to the React/Firebase emergency monitoring dashboard and coordinated work across project activities.

This was a collaborative graduation project; the contributions above describe my personal role without claiming sole ownership of every subsystem.

## Repository Structure

| Path | Purpose |
| --- | --- |
| `src/` | React application source |
| `src/components/` | Dashboard interface components |
| `src/pages/` | Login and signup views |
| `src/firebase/` | Firebase initialization |
| `src/styles/` | CSS styling |
| `public/` | Public assets |
| `docs/` | Architecture diagrams and supporting visuals |
| `package.json` | Dependencies and scripts |
| `README.md` | Project overview and instructions |

## Run the Dashboard Locally

**Prerequisites:** Node.js, npm, and an appropriately configured Firebase project.

1. Clone the repository and enter its directory.
2. Install dependencies using `npm install`.
3. Review `src/firebase/firebaseConfig.js` and configure Firebase securely.
4. Start the React development server using `npm start`.

Running the dashboard does **not** reproduce the physical Arduino hardware or connect to real emergency services. Do not publish secrets or configure a public database with unrestricted write access.

## Academic Documentation

**Program:** B.Sc. Computer Science  
**University:** Qassim University  
**Academic period:** 2024–2025  
**Project:** MUJEEB / AutoRescue

The graduation proposal/report covers the problem, related work, requirements, architecture, prototype development, testing, and proposed improvements.

If the public report is available in this repository, see [Mujeeb Proposal](Mujeeb_Proposal.pdf). Before publishing, remove student IDs or other private information from the public copy.

## Future Work

- Improve GPS acquisition and location reliability.
- Refine detection thresholds and assess false-positive behavior.
- Validate additional environmental sensors where appropriate.
- Implement secure authentication and role-based access.
- Complete a mobile application and robust alert delivery workflow.
- Explore authorized integration with emergency response services.
- Conduct controlled reliability, safety, and field evaluations before any operational use.

## Disclaimer

MUJEEB is an **educational prototype**. It must not be relied on for real emergency detection, dispatch, or vehicle safety without rigorous validation and applicable approvals.
