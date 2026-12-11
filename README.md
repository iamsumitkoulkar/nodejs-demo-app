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

# Task 2: Simple Jenkins CI/CD Pipeline (Node.js + Docker)

Automated CI/CD pipeline built with **Jenkins**, **Docker**, and **GitHub** to build, test, and deploy a Node.js application (`nodejs-demo-app`).

## Objective
Set up a Jenkins pipeline that checks out code from GitHub, installs dependencies and runs tests, builds a Docker image, and deploys the container on port `3000`[span_3](start_span)[span_3](end_span)[span_4](start_span)[span_4](end_span)[span_5](start_span)[span_5](end_span).

## Tech Stack & Tools
- **CI/CD:** Jenkins (`NodeJS-CICD-Pipeline-Task2`)[span_6](start_span)[span_6](end_span)[span_7](start_span)[span_7](end_span)
- **Runtime:** Node.js (`nodejs20` via Jenkins NodeJS plugin)[span_8](start_span)[span_8](end_span)[span_9](start_span)[span_9](end_span)[span_10](start_span)[span_10](end_span)
- **Containerization:** Docker & Docker Desktop[span_11](start_span)[span_11](end_span)[span_12](start_span)[span_12](end_span)[span_13](start_span)[span_13](end_span)
- **Source Control:** Git & GitHub (`https://github.com/iamsumitkoulkar/nodejs-demo-app`)[span_14](start_span)[span_14](end_span)[span_15](start_span)[span_15](end_span)[span_16](start_span)[span_16](end_span)

## Pipeline Stages (`Jenkinsfile`)
1. **Checkout:** Pulls the latest source code from the `main` branch on GitHub[span_17](start_span)[span_17](end_span)[span_18](start_span)[span_18](end_span)[span_19](start_span)[span_19](end_span).
2. **Build:** Installs application dependencies using `npm install`[span_20](start_span)[span_20](end_span)[span_21](start_span)[span_21](end_span).
3. **Test:** Runs automated checks/tests on the application[span_22](start_span)[span_22](end_span)[span_23](start_span)[span_23](end_span)[span_24](start_span)[span_24](end_span).
4. **Docker Build:** Builds the Docker image (`nodejs-demo-app`) using the `Dockerfile`[span_25](start_span)[span_25](end_span)[span_26](start_span)[span_26](end_span)[span_27](start_span)[span_27](end_span).
5. **Deploy:** Runs the container (`nodejs-app`) mapped to `localhost:3000`[span_28](start_span)[span_28](end_span)[span_29](start_span)[span_29](end_span).

## Key Issues Resolved During Setup
- **Missing `npm` in Jenkins:** Installed the **NodeJS** plugin in Jenkins, configured `nodejs20` under *Manage Jenkins > Tools*, and added `tools { nodejs 'nodejs20' }` to the `Jenkinsfile`[span_30](start_span)[span_30](end_span)[span_31](start_span)[span_31](end_span)[span_32](start_span)[span_32](end_span)[span_33](start_span)[span_33](end_span)[span_34](start_span)[span_34](end_span).
- **Missing `libatomic.so.1` shared library:** Installed `libatomic1` inside the Jenkins container so Node.js binaries execute cleanly[span_35](start_span)[span_35](end_span)[span_36](start_span)[span_36](end_span).
- **Git push non-fast-forward:** Ran `git pull --rebase origin main` before `git push origin main` to sync remote changes[span_37](start_span)[span_37](end_span)[span_38](start_span)[span_38](end_span).

## Verification
- Jenkins pipeline completed with `Finished: SUCCESS`[span_39](start_span)[span_39](end_span).
- Health endpoint `http://localhost:3000/health` returns `{"status":"OK","message":"Application is healthy"}`[span_40](start_span)[span_40](end_span).
- Screenshots are stored in the `screenshots/` directory[span_41](start_span)[span_41](end_span)[span_42](start_span)[span_42](end_span).
