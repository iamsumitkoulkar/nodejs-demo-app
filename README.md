# nodejs-demo-app
CI/CD Pipeline using github Actions and Docker
# Node.js Demo App — CI/CD Pipeline with GitHub Actions & DockerHub

This repository demonstrates an automated CI/CD pipeline for a Node.js sample application (`nodejs-demo-app`) using **GitHub Actions** and **DockerHub**. Every push to the `main` branch automatically sets up the environment, installs dependencies, runs tests, builds a Docker image, and pushes it to DockerHub.

## Tech Stack & Tools
- **Runtime:** Node.js (v24 in workflow)
- **Containerization:** Docker
- **CI/CD:** GitHub Actions (`.github/workflows/main.yml`)
- **Container Registry:** DockerHub
- **Version Control:** Git & GitHub

## Project Structure
```text
nodejs-demo-app/
├── .github/
│   └── workflows/
│       └── main.yml      # GitHub Actions CI/CD workflow definition
├── Dockerfile            # Container build instructions for the Node.js app
├── server.js             # Sample Node.js application entry point
├── package.json          # Project dependencies and scripts
└── README.md             # Project documentation
