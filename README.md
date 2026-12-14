# FORMIQ – Academic Assistant

FORMIQ is an academic assistant web application designed to help faculty members of Mindanao State University at Naawan (MSU Naawan) prepare syllabi and Tables of Specifications (TOS) through organized document creation, curriculum alignment, and checking features.

Development Team

Project: FORMIQ – Academic Assistant

Members:
- Zynth Ace Catipay [Project Manager]
- Khrystine D. Coronel [System Analyst]
- Mark Rainier D. Lumahang [Developer]

Institution: Mindanao State University at Naawan

Course: Bachelor of Science in Information Technology | Year 3

Academic Year: 2026–2027

## Project Overview

FORMIQ aims to simplify academic document preparation by providing an organized and accessible platform for faculty members.

## Features

- **User Login** – Provides access to the application's user interface.
- **Syllabus Preparation** – Supports the preparation and organization of academic syllabi.
- **Table of Specifications (TOS)** – Supports the creation and organization of examination specifications.
- **Curriculum Alignment** – Helps organize and align academic content.
- **Document Checking** – Provides checking features for academic documents.

## Technologies Used

- HTML
- CSS
- JavaScript
- Docker
- Nginx
- GitHub
- GitHub Actions
- Vercel

## Project Structure

```text
formiq.app/
│
├── .github/
│   └── workflows/
│       └── ci.yml
│
└── formiq-frontend/
    ├── public/
    │   ├── index.html
    │   └── assets/
    │       ├── app.js
    │       ├── style-1.css
    │       ├── style-2.css
    │       └── style-3.css
    │
    ├── Dockerfile
    ├── docker-compose.yml
    └── .dockerignore
```

## Installation and Local Setup

### Option 1: Run Directly in a Browser

1. Clone the repository:

   ```bash
   git clone https://github.com/KhrystineCoronel/formiq.app.git
   ```

2. Open the project folder:

   ```bash
   cd formiq.app/formiq-frontend
   ```

3. Navigate to the `public` folder.
4. Open `index.html` using your preferred web browser.

### Option 2: Run with Docker

**Requirements:**
- Docker Desktop installed.
- Docker Engine running.

1. Clone the repository:

   ```bash
   git clone https://github.com/KhrystineCoronel/formiq.app.git
   ```

2. Navigate to the frontend directory:

   ```bash
   cd formiq.app/formiq-frontend
   ```

3. Build and start the Docker container:

   ```bash
   docker compose up --build -d
   ```

4. Open the application:

   ```text
   http://localhost:8080
   ```

5. To stop the container:

   ```bash
   docker compose down
   ```

## Deployment

**Live Website:**  
https://formiqapp-formiq-frontend.vercel.app/

FORMIQ is deployed using Vercel and connected to the GitHub repository for automatic deployments.

## CI/CD Workflow

FORMIQ uses GitHub Actions for Continuous Integration (CI) and Vercel for Continuous Deployment (CD).

The workflow follows these steps:

1. Developers create a feature branch for their changes.
2. Changes are committed and pushed to GitHub.
3. A Pull Request is created for review.
4. GitHub Actions automatically runs the configured CI workflow.
5. Vercel creates a Preview Deployment for testing.
6. After successful checks and review, the Pull Request is merged into the `main` branch.
7. Vercel automatically creates a new Production Deployment.

## Repository

GitHub:  
https://github.com/KhrystineCoronel/formiq.app

## License

This project was developed for academic purposes as part of the group's coursework.
