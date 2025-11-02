# Team-Building Application

**Software Architecture Document (SAD)**  
**Date:** 2025-11-02

---

## Document Management and Configuration Control Information

- **Revision Number:** 0.1 (Draft)
- **Revision Release Date:** 2025-11-02
- **Purpose of Revision:** Initial draft of the SAD using SEI “Views and Beyond” template.
- **Scope of Revision:** Created initial version including introduction, architecture background, and placeholder sections for future elaboration.

---

## 1. Documentation Roadmap

This Software Architecture Document (SAD) describes the architecture of the _Team-Building Application_, a web-based system that connects organizational teams with activity providers to promote social engagement and collaboration.

### 1.1 Purpose and Scope of the SAD

The purpose of this document is to describe the software architecture of the Team-Building Application.  
It provides a comprehensive overview of the system’s design decisions, technologies, structure, and architectural rationale.

This SAD focuses on architectural-level decisions including system decomposition, communication mechanisms, deployment considerations, and quality attributes such as scalability, flexibility, and maintainability.

### 1.2 How the SAD Is Organized

The document is structured as follows:

- **Section 1:** Documentation Roadmap – overview of the document and its organization.
- **Section 2:** Architecture Background – goals, context, and main architectural approaches.
- **Section 3:** Views – architectural views representing the system from multiple perspectives.
- **Section 4:** Relations Among Views – description of how the different views relate.
- **Section 5:** Referenced Materials – references to literature or documentation sources.
- **Section 6:** Directory – glossary, acronyms, and index.

### 1.3 Stakeholder Representation

| **Stakeholder**    | **Concerns**                                                  |
| ------------------ | ------------------------------------------------------------- |
| Developers         | System modularity, maintainability, and API consistency       |
| Architects         | Scalability, extensibility, and clear component boundaries    |
| Project Managers   | Development progress tracking, technical feasibility          |
| Testers            | API reliability, integration testing, and regression coverage |
| Organization Teams | Usability, performance, and privacy of data                   |
| Activity Providers | Simplicity in creating and managing activities                |

### 1.4 Viewpoint Definitions

The SAD adopts a _multiple-view approach_ as defined in IEEE 1471-2000.  
The following viewpoints are identified for this system:

| **Viewpoint**                | **Description**                                                |
| ---------------------------- | -------------------------------------------------------------- |
| Module View                  | Logical decomposition into modules, components, and services.  |
| Component-and-Connector View | Runtime interactions between frontend, backend, and database.  |
| Allocation View              | Deployment and mapping of software elements to infrastructure. |

---

## 2. Architecture Background

### 2.1 Problem Background

#### 2.1.1 System Overview

The Team-Building Application is a web-based platform that facilitates voluntary activities between **teams within organizations** and **activity providers**.  
It promotes social engagement and strengthens inter-team collaboration by enabling teams to find and participate in activities proposed by providers.

#### 2.1.2 Goals and Context

- Provide a platform for organizations to engage their teams in community or collaborative activities.
- Allow external providers to post available activities requiring group participation.
- Enable matching between teams and activities based on interests, availability, and specialization.
- Encourage post-activity feedback to promote accountability and engagement.

The system supports two primary actor types:

1. **Team Members** – Individuals belonging to one or more organizational teams.
2. **Activity Providers** – Users who propose and manage activities.

#### 2.1.3 Significant Driving Requirements

- **Scalability:** Support multiple organizations and teams concurrently.
- **Security:** Manage authentication, authorization, and data privacy.
- **Usability:** Ensure a user-friendly and intuitive interface.
- **Extensibility:** Allow integration of future modules (e.g., notifications, analytics).
- **Performance:** Enable real-time updates for activity management and team coordination.

### 2.2 Solution Background

#### 2.2.1 Architectural Approaches

The architecture follows a **modern three-tier design**:

- **Frontend:** Web application (planned: React + TailwindCSS).
- **Backend:** Java (Micronaut framework) using Gradle for dependency management.
- **Database:** MongoDB for flexible document-based data storage.

#### 2.2.2 Analysis Results

Initial analysis indicates that the selected stack (Micronaut + MongoDB + React) provides high performance, low resource consumption, and smooth scalability for REST-based architectures.

#### 2.2.3 Requirements Coverage

Each functional and non-functional requirement is assigned a unique identifier (e.g., R1.0, R2.0) to facilitate traceability across the architectural views and system modules.

| **ID**                | **Title**                                | **Description**                                                                                                                                                                                  | **Architectural Element(s)**                                                                                                                           | **Associated Constraints**                            | **Priority** |
| --------------------- | ---------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------ | ----------------------------------------------------- | ------------ |
| <a id="R1.0"></a>R1.0 | User Account Creation and Role Selection | A user must be able to create an account in the application and choose their role — either as a _Team Member_ or an _Activity Provider_. This determines their available features in the system. | Authentication and user management service; User registration UI; Role-based access control.                                                           | -                                                     | 🔴           |
| <a id="R2.0"></a>R2.0 | Organization and Team Creation           | A user must be able to create a team within an organization                                                                                                                                      | Backend service for organization management (Micronaut) + MongoDB collections `organizations` and `teams`; Frontend forms for organization/team setup. | [C2.0.0](#C2.0.0) [C2.0.1](#C2.0.1) [C2.0.2](#C2.0.2) | 🔴           |

<!-- Future entries will include:
- R3.x for Activity Management
- R4.x for Matching and Availability
- R5.x for Feedback and Evaluation
-->

#### 2.2.4. Requirements Constraints

The table below lists the constraints associated with the system requirements, indicating business rules, technical limitations, or mandatory conditions that must be respected.

| ID                        | Associated Requirement | Description                                                                                | Type     | Notes                                     |
| ------------------------- | ---------------------- | ------------------------------------------------------------------------------------------ | -------- | ----------------------------------------- |
| <a id="C2.0.0"></a>C2.0.0 | [R2.0](#R2.0)          | If the organization does not exist yet, it can be created during the team creation process | Business | -                                         |
| <a id="C2.0.1"></a>C2.0.1 | [R2.0](#R2.0)          | The first creator of an organization is automatically added to the _Managers Team_         | Business | -                                         |
| <a id="C2.0.2"></a>C2.0.2 | [R2.0](#R2.0)          | The _Managers Team_ cannot be deleted                                                      | Business | Applies to all team management operations |

#### 2.2.5 Summary of Background Changes Reflected in Current Version

Version 0.1 establishes the baseline structure for the SAD, defining key goals, technologies, and viewpoints.

### 2.3 Product Line Reuse Considerations

Future extensions may include support for:

- Mobile application clients.
- Integration with third-party scheduling or payment systems.
- Analytics dashboards for engagement metrics.

---

## 3. Views

<!-- To be completed: include Module, Component-and-Connector, and Allocation views -->

---

## 4. Relations Among Views

<!-- To be completed: mapping between modules, components, and deployment nodes -->

---

## 5. Referenced Materials

- Bass, Clements, Kazman. _Software Architecture in Practice (2nd ed.)_, Addison Wesley, 2003.
- Clements, Bachmann, Bass, Garlan, Ivers, Little, Nord, Stafford. _Documenting Software Architectures: Views and Beyond_, Addison Wesley, 2002.
- ANSI/IEEE 1471-2000. _Recommended Practice for Architectural Description of Software-Intensive Systems._

---

## 6. Directory

### 6.1 Glossary

| **Term** | **Definition**                                                     |
| -------- | ------------------------------------------------------------------ |
| Team     | A group of members within an organization.                         |
| Activity | A task or event proposed by a provider for team participation.     |
| Provider | An individual or organization that creates and manages activities. |
| Member   | A user associated with one or more teams.                          |
| SAD      | Software Architecture Document.                                    |

### 6.2 Acronym List

| **Acronym** | **Definition**                    |
| ----------- | --------------------------------- |
| API         | Application Programming Interface |
| SAD         | Software Architecture Document    |
| UML         | Unified Modeling Language         |
| DB          | Database                          |
| UI          | User Interface                    |

---

## Appendix A – Future Work

- Define Module, Component-and-Connector, and Allocation views.
- Add architecture diagrams (UML or C4 model).
- Specify REST API endpoints and data models.
- Expand non-functional requirements (security, performance, scalability).

---

_End of Document_