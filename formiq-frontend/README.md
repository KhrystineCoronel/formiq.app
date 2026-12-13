# FORMIQ frontend

This package preserves the supplied HTML prototype, with CSS and JavaScript extracted into separate files. It uses plain HTML/CSS/JS and Week 17 Template C (Nginx), not React. No npm build is required. Demo credentials and browser storage are for demonstration only; do not enter real academic or personal information.

## Run locally
Open public/index.html or run `python -m http.server 8080 --directory public` from this folder and open http://localhost:8080.

## Run with Docker
1. Install Docker Desktop and ensure the engine is running.
2. Run `docker compose up --build -d`.
3. Open http://localhost:8080.
4. Inspect with `docker compose ps` and `docker compose logs web`.
5. Stop with `docker compose down`.

## GitHub
Place this folder under frontend/ in the shared repository (or use it as the root if frontend-only). Create a feature branch, add the frontend files, commit, push and open a pull request. Do not commit secrets.

## Backend handoff
The existing app uses localStorage/sessionStorage and demo login. Replace these with agreed API endpoints for authentication, documents, mappings, reviews, signatures and users. Server must enforce role permissions and validation. API contract is not yet supplied; no live API is implemented. Curriculum sample content requires validation. Do not claim this is a complete full-stack system.

## Defense checks (pending manual verification)
- Login with each demo role; reject incorrect credentials.
- Create/edit/save syllabus and TOS; check calculations and export.
- Submit a document, inspect it as reviewer, test signature requirements.
- Switch mixed roles; inspect admin user management.
- Refresh, inspect browser console and verify Docker logs.
- Deploy the public directory to a static host and verify the public URL.

Docker build and browser workflow tests have not been executed in the authoring environment.
