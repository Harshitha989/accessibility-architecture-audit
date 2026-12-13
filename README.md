# Accessibility Baseline & Repository Architecture Audit

## Project Overview

This project was created as part of the RabTech Academy Full Stack Development Internship.

The objective is to perform an accessibility audit of a public-facing website, identify usability and accessibility issues, and establish a clean monorepo-style architecture for future web application development.

**Website Audited:** [Amazon.in](https://www.amazon.in/)

## Audit Results

The website was tested using Google Chrome Lighthouse and manual keyboard navigation.

| Category       | Lighthouse Score |
| -------------- | ---------------: |
| Accessibility  |               96 |
| Best Practices |               73 |

### Key Observations

1. Dialog and alertdialog elements were reported without accessible names.
2. An invalid autocomplete attribute was reported on the login input.
3. Security configuration warnings were reported by Lighthouse.
4. Keyboard navigation was tested manually.
5. Visible keyboard focus indicators were observed.

See [Accessibility Audit](docs/accessibility-audit.md) for detailed findings.

## Technology Stack

The planned application architecture uses:

- React.js – Frontend
- Node.js – Backend runtime
- Express.js – API development
- SQL – Database
- Git and GitHub – Version control

## Repository Structure

```text
accessibility-architecture-audit/
│
├── client/
├── server/
├── docs/
│   ├── screenshots/
│   ├── amazon-lighthouse-report.html
│   ├── accessibility-audit.md
│   └── architecture.md
│
├── tests/
├── README.md
└── .gitignore
```

## Documentation

| File                                 | Description                                      |
| ------------------------------------ | ------------------------------------------------ |
| `docs/accessibility-audit.md`        | Audit findings and keyboard testing observations |
| `docs/architecture.md`               | Project architecture and development setup       |
| `docs/amazon-lighthouse-report.html` | Exported Lighthouse report                       |
| `docs/screenshots/`                  | Audit evidence screenshots                       |

## Architecture

The project follows a client-server architecture.

```text
User
  |
  v
React Frontend
  |
  v
Express Backend API
  |
  v
SQL Database
```

The current repository provides the initial folder structure and documentation. Application implementation will be added in future development stages.

## Getting Started

### Prerequisites

- Node.js
- npm
- Git
- Visual Studio Code

### Verify installation

```bash
node -v
npm -v
git --version
```

### Development Status

- [x] Website selected for audit
- [x] Lighthouse audit performed
- [x] Manual keyboard testing performed
- [x] Initial repository structure created
- [x] Audit documentation prepared
- [x] Architecture documentation prepared
- [ ] Frontend application implementation
- [ ] Backend API implementation
- [ ] Automated testing

## Future Improvements

- Develop an accessible login interface.
- Implement backend APIs.
- Integrate SQL database functionality.
- Add automated accessibility tests.
- Improve accessibility based on audit findings.

## Internship

**Organization:** RabTech Academy
**Task:** Accessibility Baseline & Repository Architecture Audit
**Domain:** Full Stack Web Development

---

*This project is an educational accessibility audit and initial application architecture exercise.*
