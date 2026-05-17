# 🛍️ Online Inclusive Resale Marketplace Platform

### Business Requirements & Agile Analysis Project

---

## 📖 Project Overview

The **Online Inclusive Resale Marketplace Platform** is a business and systems analysis project that simulates a production-grade e-commerce marketplace designed to support independent resellers.

The platform defines a structured, end-to-end workflow covering user onboarding, product listing management, administrative approval processes, and advanced search and filtering capabilities.

This repository demonstrates end-to-end **Business Analysis (BA)** competencies — including requirements elicitation, process modeling, Agile documentation, and SDLC alignment — through a complete set of professional BA artifacts.

---

## 🎯 Project Objectives

- Enable secure and scalable reseller onboarding via a structured web platform
- Define standardized product listing creation and submission workflows
- Implement administrative review and approval processes for content governance
- Improve product discoverability through advanced search and filtering functionality
- Support scalable marketplace operations through documented business rules
- Align system design with real-world marketplace and e-commerce requirements

---

## 🧩 Business Analysis Deliverables

This repository includes a complete suite of Business Analyst artifacts:

| Artifact                                     | Description                                             |
| -------------------------------------------- | ------------------------------------------------------- |
| **Business Requirements Document (BRD)**     | High-level business goals, scope, and stakeholder needs |
| **Functional & Non-Functional Requirements** | Detailed system requirement specifications              |
| **User Stories with Acceptance Criteria**    | Agile-format stories mapped to business requirements    |
| **BPMN Process Models**                      | Business process flows for all core workflows           |
| **Requirements Traceability Matrix (RTM)**   | End-to-end traceability from business need to test case |
| **Product Backlog (Epics & User Stories)**   | JIRA-style backlog with prioritized epics and stories   |
| **Agile Sprint Planning Samples**            | Example sprint plans with story point estimates         |
| **SDLC Documentation**                       | Process mapping and lifecycle phase documentation       |

These deliverables demonstrate practical experience translating business needs into structured, actionable system requirements.

---

## 🔄 BPMN Process Models

Four core business process flows are defined and documented:

| Process                                         | Description                                                    |
| ----------------------------------------------- | -------------------------------------------------------------- |
| **BPMN 1 — User Registration & Authentication** | Secure user onboarding with validation and session management  |
| **BPMN 2 — Listing Submission & Approval**      | Reseller listing creation with admin review and approval gates |
| **BPMN 3 — Marketplace Search & Filter**        | Buyer-facing search, filtering, and listing discovery          |
| **BPMN 4 — Administrative Listing Management**  | Centralized admin dashboard for listing lifecycle management   |

---

## ⚙️ Reference Technology Stack

> The technologies below represent the **conceptual system architecture** used to support requirement modeling and system design. This project is a BA/analysis deliverable, not a development implementation.

| Layer                  | Technology                                     |
| ---------------------- | ---------------------------------------------- |
| **Frontend**           | React.js, JavaScript, CSS                      |
| **Backend**            | Java, Spring Boot, RESTful APIs, Hibernate ORM |
| **Database**           | MySQL                                          |
| **Project Management** | Jira (Agile / Scrum)                           |
| **Process Modeling**   | Lucidchart (BPMN Diagrams)                     |
| **API Documentation**  | Postman                                        |
| **Version Control**    | Git & GitHub                                   |
| **Containerization**   | Docker                                         |

---

## 🔄 SDLC & Agile Methodology

This project follows an **Agile Scrum-based SDLC** approach, emphasizing iterative delivery and continuous stakeholder collaboration.

Key practices applied:

- Sprint planning and backlog prioritization
- User story decomposition from functional requirements
- Iterative requirement refinement across sprints
- Stakeholder feedback integration at each delivery cycle
- Functional validation through defined acceptance criteria
- Business process alignment through BPMN modeling

---

## 🏗️ System Architecture (Conceptual Overview)

The platform is designed using a **layered web application architecture**, ensuring clear separation of concerns between the presentation, business logic, and data persistence layers.

```
┌────────────────────────────────────────────┐
│              Presentation Layer             │
│         React.js · CSS3 · JavaScript        │
├────────────────────────────────────────────┤
│              Business Logic Layer           │
│      Spring Boot · REST APIs · Services     │
├────────────────────────────────────────────┤
│             Data Persistence Layer          │
│          Hibernate ORM · MySQL DB           │
└────────────────────────────────────────────┘
```

This architecture supports scalability, maintainability, and a clear responsibility boundary across all system components.

### Architecture Diagram

> See `/diagrams/architecture.png` for the full system architecture diagram.

---

## 👤 Author

**Minh Hoang Vu**
This project was developed as part of a professional BA portfolio to demonstrate applied Agile and SDLC competencies in a real-world marketplace context.

---

## 📄 License

This project is intended for portfolio and educational purposes.
