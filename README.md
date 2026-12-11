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
Set up a Jenkins pipeline that checks out code from GitHub, installs dependencies and runs tests, builds a Docker image, and deploys the container on port `3000`.

## Tech Stack & Tools
- **CI/CD:** Jenkins (`NodeJS-CICD-Pipeline-Task2`)
- **Runtime:** Node.js (`nodejs20` via Jenkins NodeJS plugin)
- **Containerization:** Docker & Docker Desktop
- **Source Control:** Git & GitHub (`https://github.com/iamsumitkoulkar/nodejs-demo-app`)

## Pipeline Stages (`Jenkinsfile`)
1. **Checkout:** Pulls the latest source code from the `main` branch on GitHub.
2. **Build:** Installs application dependencies using `npm install`.
3. **Test:** Runs automated checks/tests on the application.
4. **Docker Build:** Builds the Docker image (`nodejs-demo-app`) using the `Dockerfile`.
5. **Deploy:** Runs the container (`nodejs-app`) mapped to `localhost:3000`.

## Key Issues Resolved During Setup
- **Missing `npm` in Jenkins:** Installed the **NodeJS** plugin in Jenkins, configured `nodejs20` under *Manage Jenkins > Tools*, and added `tools { nodejs 'nodejs20' }` to the `Jenkinsfile`.
- **Missing `libatomic.so.1` shared library:** Installed `libatomic1` inside the Jenkins container so Node.js binaries execute cleanly.
- **Git push non-fast-forward:** Ran `git pull --rebase origin main` before `git push origin main` to sync remote changes.

## Verification & Screenshots
- Jenkins pipeline completed with `Finished: SUCCESS`.
- Health endpoint `http://localhost:3000/health` returns `{"status":"OK","message":"Application is healthy"}`.

### Jenkins CI/CD Pipeline Execution
![Jenkins CI/CD Deploy](screenshots/jenkins-deploy.png)

### Application Deployment & Health Verification
![Deploy Success](screenshots/deploy-success.png)