Welcome to the work-journal wiki!

# Software Requirements Specification (SRS)

## 1. Document Information

- Project Name: my Work Journal
- Document Type: Software Requirements Specification
- Version: 1.0
- Date: 2026-09-28
- Status: Draft for development and review

## 2. Introduction

my Work Journal is a full-stack application for recording and managing daily work activity. The system enables users to create work entries, view them by date, update them, and delete them. Each entry captures key information such as the work date, title, detailed description, category, and status.

The application is composed of:

- A Spring Boot backend exposing a REST API
- A React + TypeScript frontend for user interaction
- A PostgreSQL database for persistent storage

The goal of the system is to provide a simple and effective way to maintain a personal work log and review previous work activity over time.

## 3. Purpose

The purpose of this SRS is to define the functional and non-functional requirements for the my Work Journal application, including user-facing behavior, system interactions, data handling, and quality expectations.

## 4. Product Scope

### In Scope

- Create a work entry for a specific date
- View entries grouped by selected date
- Edit an existing work entry
- Delete an entry
- Store entry data in a database
- Expose a REST API for CRUD operations
- Support local development with frontend and backend running separately

### Out of Scope

- Multi-user authentication and authorization
- Role-based access control
- Advanced analytics or reports
- File attachments or image uploads
- Integration with third-party productivity platforms
- Offline synchronization
- Calendar sharing or collaborative journaling

## 5. Product Perspective

The application is a standalone full-stack productivity tool designed for a single user or small team working in a local development environment. It follows a standard client-server architecture:

- Frontend: React application running in the browser
- Backend: Spring Boot REST API
- Persistence: PostgreSQL database

The system interaction flow is:

Client browser -> React UI -> REST API -> Spring Service -> JPA Repository -> PostgreSQL

## 6. Users and Stakeholders

### Primary Users

- Individual users who want to log daily work tasks and progress
- Users tracking work activities by date and category

### Secondary Stakeholders

- Developers maintaining the application
- System administrators configuring the local environment
- Future product owners who may extend the feature set

## 7. User Characteristics

Users are expected to:

- Be familiar with basic web application interaction
- Understand simple date-based record management
- Prefer a lightweight and fast interface over complex workflows
- Need a practical method for documenting recent work activity

## 8. Functional Requirements

### FR1: Create Work Entry

The system shall allow a user to create a work entry with the following fields:

- workDate
- title
- description
- category
- status

The system shall persist the created entry in the database and return the saved record.

### FR2: View Work Entries

The system shall allow a user to view all stored entries or filter entries by the selected date.

The frontend shall display entries associated with the selected calendar date and provide a clear summary of the day’s work.

### FR3: Update Work Entry

The system shall allow a user to edit an existing entry.

The update operation shall preserve the entry identity while allowing changes to fields such as:

- title
- description
- category
- status
- workDate

### FR4: Delete Work Entry

The system shall allow a user to remove an existing work entry from the system.

After deletion, the entry shall no longer appear in the list and shall no longer be persisted in the database.

### FR5: Date-Based Journal View

The system shall support selection of a date and display work entries associated with that date.

The application shall include navigation for moving between months and selecting a date from a calendar-like interface.

### FR6: Entry Categorization

The system shall support categorization of journal entries with predefined categories such as:

- DEVELOPMENT
- TECHNICAL
- MEETING
- SUPPORT
- LEARNING
- OTHER

### FR7: Entry Status Handling

The system shall store an entry status value. The current implementation uses DRAFT as the default/created status, and the system shall support status updates when editing entries.

### FR8: API Exposure

The system shall expose a RESTful API at /api/work-entries with support for:

- GET all entries
- POST new entry
- PUT update existing entry
- DELETE specific entry

### FR9: Data Validation

The system shall validate required entry data before saving, including:

- title should not be empty
- workDate should be provided in a valid date format
- description should be a valid string value
- category should correspond to an accepted value in the allowed set

### FR10: Error Handling

The system shall provide user-visible or server-side handling for invalid requests, missing records, and failed database operations.

Examples include:

- database write failure
- requested entry not found
- request format invalid

## 9. Non-Functional Requirements

### NFR1: Performance

The application shall respond quickly for typical use cases, with list, create, update, and delete operations completing within a reasonable time under a normal local environment.

### NFR2: Reliability

The application shall prevent data loss for standard create, update, and delete actions under normal operation conditions and shall handle database errors gracefully.

### NFR3: Usability

The UI shall be simple, clear, and intuitive for a user entering work information on a daily basis.

Text fields and controls shall be easy to understand without special training.

### NFR4: Maintainability

The codebase shall be structured in a way that separates concerns between:

- frontend presentation
- backend controllers
- business logic services
- persistence layer

This separation supports future enhancements and debugging.

### NFR5: Portability

The application shall run on standard development environments using:

- Java 21
- Node.js and npm
- PostgreSQL
- Windows or compatible operating systems

### NFR6: Security

The current version is intended for local use and does not include authentication or authorization. The system shall avoid exposing sensitive database credentials in source-controlled files in production environments.

### NFR7: Scalability

The current design is suitable for a single-user or small-team local usage model. It does not currently target large-scale multi-user enterprise workloads.

## 10. Data Requirements

Each work entry shall include the following information:

| Field | Type | Description |
| --- | --- | --- |
| id | Long | Unique identifier |
| workDate | LocalDate | Date of the work performed |
| title | String | Brief summary of the task |
| description | String | Detailed note or description |
| category | String | Category of the work |

### Database Storage

The application stores entries in a PostgreSQL database table named work_entries.

## 11. External Interface Requirements

### 11.1 Frontend Interface

The frontend shall provide a browser-based interface with controls to:

- choose a date
- enter a title
- enter a description
- select a category
- submit the entry
- edit and delete existing entries

### 11.2 Backend API Interface

The API shall support HTTP requests through standard REST endpoints.

Base URL:

http://localhost:8080/api/work-entries

Endpoints:

- GET /api/work-entries
- POST /api/work-entries
- PUT /api/work-entries/{id}
- DELETE /api/work-entries/{id}

### 11.3 Database Interface

The backend shall connect to PostgreSQL using configured datasource settings and maintain the work_entries table.

## 12. System Constraints

- The application depends on PostgreSQL being available locally or via configured environment settings.
- The frontend uses the configured base API URL and expects the backend to be running.
- CORS must be enabled for local frontend access from the development server.
- The system is currently designed for local development, not production-grade multi-user deployment.

## 13. Assumptions and Dependencies

### Assumptions

- Users will maintain a personal or small-team log of daily work activity.
- The application will primarily be used in a local development environment.
- Database connection details will be configured before startup.

### Dependencies

- Java 21 runtime
- Spring Boot framework
- PostgreSQL database
- Node.js and npm
- React frontend tooling

## 14. User Stories

- As a user, I want to record what I worked on for a specific date so I can maintain a personal work log.
- As a user, I want to categorize my work so I can quickly see patterns in my activities.
- As a user, I want to edit an existing entry so I can correct mistakes or update details.
- As a user, I want to delete entries I no longer need so my journal stays clean.
- As a user, I want to browse by date so I can review work performed on a given day.

## 15. Acceptance Criteria

### Acceptance Criterion 1: Create Entry

Given a user enters valid work data and submits the form, when the request is processed, then the app shall store the entry and display it in the selected date view.

### Acceptance Criterion 2: Update Entry

Given an existing work entry is selected for editing, when the user submits revised data, then the entry shall be updated in the database and the UI shall reflect the latest values.

### Acceptance Criterion 3: Delete Entry

Given an existing work entry is selected for deletion, when the delete action is confirmed, then the entry shall be removed from the UI and database.

### Acceptance Criterion 4: Date Filtering

Given a user selects a calendar date, when the list loads, then only entries matching that date shall be displayed.

### Acceptance Criterion 5: API Behavior

Given valid HTTP requests are sent to the REST endpoints, when the backend processes them, then the appropriate result shall be returned and data shall be persisted or updated accordingly.

## 16. Risks and Open Issues

- No user authentication is currently implemented.
- Status values and categories may need stricter validation in future versions.
- The project is currently local-development oriented and may require additional configuration for production deployment.
- Database credentials should be externalized for any shared or production environment.

## 17. Summary

my Work Journal is a lightweight daily work tracking application that allows users to log, review, edit, and delete work entries. The current implementation covers the essential CRUD flow, date-based journaling, and category management in a simple full-stack architecture using Spring Boot, React, and PostgreSQL.

This SRS provides the baseline requirements for the current product and can be extended as new capabilities are added.
