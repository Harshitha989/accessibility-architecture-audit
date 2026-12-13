# Project Architecture

## 1. Project Overview

**Project Name:** Accessibility Baseline & Repository Architecture Audit

This repository provides a basic monorepo structure for developing and testing an accessible web application.

The project is organized into separate folders for frontend, backend, documentation and testing.

## 2. Technology Stack

| Technology | Purpose |
|---|---|
| HTML, CSS, JavaScript | Web development |
| React.js | Frontend development |
| Node.js | Backend runtime |
| Express.js | Backend API |
| SQL | Database management |
| Git and GitHub | Version control |

## 3. Repository Structure

```text
accessibility-architecture-audit/
│
├── client/
│   └── Frontend application
│
├── server/
│   └── Backend application and API
│
├── docs/
│   ├── screenshots/
│   ├── amazon-lighthouse-report.html
│   ├── accessibility-audit.md
│   └── architecture.md
│
├── tests/
│   └── Application test cases
│
├── README.md
└── .gitignore
```

## 4. Architecture and Responsibilities

### Client

The client folder contains the frontend application.

Responsibilities:
- Display the user interface.
- Provide accessible forms and navigation.
- Handle user interactions.
- Communicate with backend APIs.

### Server

The server folder contains backend application logic.

Responsibilities:
- Handle API requests.
- Validate incoming data.
- Process application logic.
- Communicate with the database when configured.

### Docs

The docs folder contains project documentation and audit evidence.

Responsibilities:
- Store Lighthouse reports.
- Store accessibility screenshots.
- Maintain accessibility audit findings.
- Explain the project architecture.

### Tests

The tests folder contains test cases.

Responsibilities:
- Test application functionality.
- Verify form validation.
- Check keyboard navigation.
- Verify accessible user interactions.

## 5. Application Communication

The planned application follows a client-server architecture.

```text
User
  |
  v
React Frontend
  |
  v
Express API
  |
  v
Backend Logic
  |
  v
SQL Database (when configured)
```

The frontend sends requests to the backend API. The backend processes requests and communicates with the database when required.

## 6. Local Development Setup

### Prerequisites

Install the following tools:

- Node.js (LTS version)
- npm
- Visual Studio Code
- Git

### Verify installation

Run these commands in the terminal:

```bash
node -v
npm -v
git --version
```

### Development workflow

1. Clone the GitHub repository.
2. Open the project in VS Code.
3. Install frontend and backend dependencies after their respective package.json files are created.
4. Start the backend server.
5. Start the frontend development server.
6. Test the application in a browser.

**Note:** The current repository contains the initial folder skeleton and documentation. Application code, package files and database configuration will be added during implementation.

## 7. First Vertical Feature Slice: Accessible Login Form

The first planned feature is an accessible login form.

### Frontend

- Create a login form.
- Add properly associated labels.
- Support keyboard navigation.
- Display visible focus indicators.
- Show clear validation messages.

### Backend

- Create a login API endpoint.
- Validate incoming form data.
- Return appropriate success or error responses.

### Testing

- Verify that form fields can be accessed using Tab.
- Verify that labels are available to assistive technologies.
- Check required-field validation.
- Test keyboard interaction and visible focus.

## 8. Accessibility Principles

The application will follow these principles:

- Keyboard accessibility.
- Clear form labels.
- Visible focus indicators.
- Meaningful accessible names.
- Proper semantic HTML.
- Understandable error messages.

## 9. Future Improvements

- Implement the React frontend.
- Implement Express backend APIs.
- Integrate an SQL database.
- Add automated tests.
- Run Lighthouse accessibility audits.
- Improve accessibility based on test results.

## 10. Conclusion

This architecture provides a clear separation between frontend, backend, documentation and testing. It establishes a foundation for building an accessible and maintainable web application.