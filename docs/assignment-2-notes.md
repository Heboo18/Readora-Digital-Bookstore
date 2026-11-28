# Assignment #2 Notes — Readora Project

In this assignment, I worked on setting up and running the **Readora** project using Docker and Docker Compose so the server, frontend, and database run together in an organized way instead of starting each part separately and manually.

## 1. Why Use Containers
Organizing the project's components into a single cohesive setup:
- **Frontend:** Built and served through Nginx on port `3000`.
- **Backend/Server:** Runs the application code on port `8000` with the `/api/health` readiness endpoint.
- **Database:** Runs on port `5432` with a persistent `volume` so data is not lost on restarts.

## 2. Things I Ran Into and Learned
- **Healthcheck states (`unhealthy` or starting):** I noticed a container can be running while still not fully ready or needing proper timing and tuning for the health check, and after updating and following through, the status became clear and stable.
- **Docker Desktop not running:** Sometimes I opened the terminal and ran Docker commands without starting Docker Desktop first, which caused a connection error until I launched it.
- **Pushing to GitHub:** I organized my changes and pushed them to the repository while keeping commits clean and documenting the steps.

## 3. Takeaway
The most helpful part of this assignment was following a clear sequence of steps (build → run → check status → push changes). Breaking work into small, clear steps makes it easier to read errors and fix them calmly, even amid study pressure and difficult surrounding conditions.
