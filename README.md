# Node.js Application with Docker, CI/CD & GCP Deployment

A containerized Node.js web application featuring multi-container orchestration with Docker Compose and an automated CI/CD pipeline using GitHub Actions, Docker Hub, and Google Cloud Platform (GCP).

## DevOps & CI/CD Pipeline Overview

Every push to the `main` branch triggers the automated workflow defined in `.github/workflows/main.yml`:

1. **Source Checkout:** Pulls the latest codebase using `actions/checkout@v6`.
2. **Docker Hub Authentication:** Logs into Docker Hub securely via GitHub Secrets (`DOCKERHUB_USERNAME`, `DOCKERHUB_TOKEN`).
3. **Build & Push Image:** Builds the Docker image from the repository context and pushes it to Docker Hub as `docker-compose-project:latest` using `docker/build-push-action@v7`.
4. **Automated GCP Deployment:** Connects to a GCP Virtual Machine over SSH (`appleboy/ssh-action@v1`), pulls the latest repository and Docker image updates, and restarts the stack cleanly (`docker compose pull` → `docker compose down` → `docker compose up -d`).

## Project Structure

```text
├── .github/workflows/
│   └── main.yml           # GitHub Actions CI/CD pipeline (Docker Hub + GCP)
├── public/                # Frontend static assets (HTML, CSS, JS)
├── db.js                  # Database connection configuration
├── server.js              # Main Node.js application server
├── dockerfile             # Docker image build instructions
├── docker-compose.yml     # Multi-container orchestration setup
└── package.json           # Node.js dependencies and scripts
