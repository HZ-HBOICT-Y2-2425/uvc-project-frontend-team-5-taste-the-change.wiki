# Deployment Pipeline for SvelteKit Application

This document outlines the development pipeline used for deploying the SvelteKit application, including the steps taken to fulfill all required skills up to level 2.4 and 3.1. The pipeline was created and tested as part of the team’s collaborative efforts.

## Table of Contents

1. [Chosen Development Pipeline](#1-chosen-development-pipeline)
   - [Key Features](#key-features)
2. [Suitable Development Pipeline](#11-suitable-development-pipeline)
   - [Pipeline Jobs](#pipeline-jobs)
3. [Build Process Trigger](#12-build-process-trigger)
4. [Developer Notifications](#21-developer-notifications)
5. [Working Software Output](#22-working-software-output)
6. [UML Sequence Diagram](#23-uml-sequence-diagram)
7. [Containerization](#24-containerization)
   - [Implementation](#Implementation)
8. [Environmental Parameters Management](#31-environmental-parameters-management)
   - [Example](#example)
9. [Summary of Achievements](#summary-of-achievements)
10. [Next Steps](#next-steps)
11. [Proof of Team Efforts](#proof-of-team-efforts)

## 1. Chosen Development Pipeline

The development pipeline is designed to ensure seamless integration, testing, and deployment of the SvelteKit application. It utilizes GitHub Actions as the CI/CD tool and includes automated processes for code validation, testing, and deployment to production.

### Key Features:

- Automated builds and tests triggered on code pushes.
- Informative feedback to developers when a build fails.
- Integrated containerization for consistent environments.
- Separation of environmental parameters for secure configuration management.

## 1.1 Suitable Development Pipeline

The development pipeline is initiated by a push event to every branch and the `main` branche, ensuring that changes are validated before merging into production. The pipeline is implemented in a YAML file with the following jobs:

### Pipeline Jobs:

1. **Checkout Code**: Ensures the latest code from the repository is used.
2. **Setup Node.js**: Sets up the required Node.js environment (v20).
3. **Install Dependencies**: Automatically installs the necessary npm packages.
4. **Run Linter (ESLint)**: Checks code quality and provides feedback.
5. **Run Tests**: Executes automated tests to validate functionality.
6. **Build Application**: Compiles the application.
7. **Deploy to Hosting**: Deploys the application to Vercel.

## 1.2 Build Process Trigger

The build process is automatically triggered whenever code is merged into main or a pull request is created. The pipeline ensures that:

- All builds are consistent with the latest code.
- Developers receive immediate feedback on any issues.

![image](https://github.com/user-attachments/assets/c2ff7d62-280b-4c44-aeb9-890dd0bc5148)
![image](https://github.com/user-attachments/assets/e128e74f-9ad5-4480-8ae5-cf2a6f58a00a)


## 2.1 Developer Notifications

When a build fails, GitHub Actions provides clear and actionable error messages. These notifications help developers quickly address issues, ensuring that only validated code reaches production.
![image](https://github.com/user-attachments/assets/5d003edc-196b-48a6-a604-68b2acfdbe99)

## 2.2 Working Software Output

The pipeline guarantees that every successful run produces a working build of the SvelteKit application. This is verified through automated tests and manual QA checks (User testing).
_Refer to the picture below and 1.2's first screenshot as an example of a successfully built push_

![image](https://github.com/user-attachments/assets/640130ba-6478-4303-aec0-730624efe8d9)
This is a picture of a merge into main to show that all tests have passed succesfully, and the code is deployed in vercel automaticly. 

## 2.3 UML Sequence Diagram
Below are 2 UML sequence diagrams illustrating the operation of the pipeline (succes and failed):

### Succcesful Deployment
![image](https://github.com/user-attachments/assets/d29580db-fb90-4747-9408-172d0caf790b)

This diagram represents the sequence of events in the process of deploying a SvelteKit app to Vercel using GitHub Actions. 
Here’s a breakdown of each step:

**Push Event to 'main' Branch:**
The process starts when a push event is triggered to the main branch in the GitHub repository.

**Checkout Code:**
The code is checked out from the repository using GitHub Actions' checkout step, ensuring that the most recent version of the code is available for deployment.

**Setup Node.js:**
Node.js is set up with version 20 on the GitHub Actions runner. 
This step ensures that the environment matches the app's requirements for running.

**Run npm install:**
Dependencies are installed using `npm install`. This installs all necessary packages defined in the package.json file.
Once successful, a confirmation of dependencies being installed is shown.

**Run npm run build:**
The build process is executed using `npm run build`. This step compiles the SvelteKit application and prepares it for deployment.
Upon success, a confirmation of the build being successful is shown.

**Deploy to Vercel:**
The final step deploys the application to Vercel using the Vercel CLI (`npx vercel --prod`).
A successful deployment message confirms that the app is now live on Vercel.

**Summary of the UML Sequence:**
* **GitHub Actions Runner** initiates the process, checking out the repository and setting up the necessary environment (Node.js, dependencies).
* **Node.js** performs setup and handles the build and installation tasks.
* **Vercel** is responsible for deploying the app after it has been successfully built.

### Failed Deployment 
![image](https://github.com/user-attachments/assets/08fe3785-fc87-4007-a937-33bceb2911d6)
This UML sequence diagram represents a **failed** deployment process for a SvelteKit app to Vercel using GitHub Actions. Here’s an explanation of the events:

### Process Breakdown:
**Push Event to 'main' Branch:**
The process starts when a push event is triggered to the main branch in the repository.

**Checkout Code:**
The code is checked out from the repository to the GitHub Actions runner, ensuring the latest code is ready for the pipeline.

**Setup Node.js:**
Node.js version 18 is set up in the environment to match the application’s requirements. This is a preparatory step for running Node.js-based scripts.

**Run npm install:**
Dependencies are installed using `npm install`. This step fetches the required libraries and packages listed in the package.json file.

**Simulate Error:**
During the dependency installation process, an error occurs (exit code 1). This could be due to a missing package, a conflict, or a misconfiguration.

**Abort Workflow Due to Error:**
The error prevents the workflow from proceeding further. As a result, the pipeline is aborted.
No further steps (such as building the project or deploying to Vercel) are triggered.

**No Build or Deploy Triggered:**
Since the workflow terminates prematurely, the application is neither built nor deployed.

## **2.4 Containerization Applied**

Containerization ensures that the backend services are packaged, tested, and deployed along with all their required dependencies, providing a consistent and reproducible runtime environment. This process is implemented in our backend deployment pipeline using **Docker Compose**.

### **Implementation**
- **Packaging**: Each backend service is defined as a Docker container in the `docker-compose.yml` file. The pipeline builds Docker images for services like `Articles API`, `Recipes API`, and `Goals API`, ensuring they include dependencies such as Node.js and npm packages.
  
- **Testing**: Although not yet fully implemented, the pipeline structure supports adding automated tests (e.g., unit or integration tests) before building Docker images. This ensures the functionality of services before deployment.

- **Deployment**: The pipeline uses the `docker-compose up -d` command to deploy the containers to the target environment. The images are also pushed to Docker Hub, enabling reuse across environments.

#### **Evidence**
1. **Docker Compose Usage**:
   ```yaml
   docker-compose -f docker-compose.yml build
   docker-compose -f docker-compose.yml push
   docker-compose -f docker-compose.yml up -d

## 3.1 Environmental Parameters Management

Environmental parameters, such as API keys and deployment tokens, are managed separately using GitHub Secrets. This ensures:

- Sensitive information is securely stored and accessed.
- The deployment process remains reproducible and secure.

### Example:

- `VERCEL_TOKEN` is stored as a secret in the GitHub repository and accessed in the deployment step.

```yaml
- name: Deploy to Vercel
  run: npx vercel --token ${{ secrets.VERCEL_TOKEN }} --prod --yes
```

## Summary of Achievements

The team has successfully implemented and tested the pipeline, fulfilling the following:

- **1.1-1.2**: Automated and triggered builds.
- **2.1-2.3**: Notifications, working software, and UML sequence diagram.
- **2.4**: Containerization with Docker.
- **3.1**: Secure environmental parameter management.

This demonstrates the application of skills required up to level 2.4 and 3.1. The pipeline is reliable, scalable, and adheres to best practices for modern application development.

## Next Steps

To aim for an excellent grade, the team may consider:

- Implementing additional pipeline stages for performance monitoring.
- Expanding test coverage to include edge cases.
- Introducing integration tests for multi-service applications.

## Proof of Team Efforts

- Commit history showing collaboration.
- Screenshots of successful pipeline runs.
- UML sequence diagram image.
- Docker image logs demonstrating successful builds.
- GitHub Actions configuration (provided above).