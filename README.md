# Jenkins CI/CD Pipeline Using Docker

## 1. Project Overview

This project demonstrates a simple Continuous Integration and Continuous Deployment (CI/CD) pipeline using Jenkins and Docker.

The pipeline automatically builds, tests, and deploys a web application whenever changes are pushed to the GitHub repository.

## 2. Objective

To automate the application build and deployment process using Jenkins and Docker, reducing manual work and demonstrating the basic concepts of CI/CD.

## 3. Tools and Technologies

- Jenkins – CI/CD automation
- Docker – Containerization
- Git – Version control
- GitHub – Source code repository
- Nginx – Web server
- Ubuntu (WSL2) – Local development environment

## 4. Project Structure

```text
jenkins-cicd-task/
│
├── Dockerfile
├── Jenkinsfile
├── index.html
├── README.md
```

## 5. Pipeline Stages

The Jenkins pipeline contains three main stages:

### Build

- Builds a Docker image using the Dockerfile.
- Creates a versioned image using the Jenkins build number.

### Test

- Runs the Docker container temporarily.
- Checks whether the web application responds successfully.
- Uses curl to verify the application.

### Deploy

- Removes the previous application container.
- Deploys the newly built Docker image.
- Makes the application available on port 8081.

## 6. Automatic Pipeline Trigger

Jenkins is configured with Poll SCM to check the GitHub repository for code changes every minute.

When a new commit is detected, Jenkins automatically starts the pipeline.

## 7. Application Deployment

The application is deployed using Docker and Nginx.

Access the application locally:

```text
http://localhost:8081
```

## 8. Verification and Results

The pipeline was successfully executed in Jenkins.

The following activities were verified:

- Docker image built successfully.
- Application test completed successfully.
- Docker container deployed successfully.
- Web application accessed through the browser.
- GitHub code changes detected by Jenkins.
- Automatic pipeline execution verified.

## 9. GitHub Repository

Repository:

[https://github.com/alakanandathalekkara-lgtm/jenkins-cicd-task](https://github.com/alakanandathalekkara-lgtm/jenkins-cicd-task)

## 10. Screenshots

The following screenshots document the project:

1. Jenkins dashboard.
2. Jenkins pipeline stages.
3. Successful pipeline console output.
4. Docker container running.
5. Deployed web application.
6. GitHub repository files.
7. Poll SCM configuration.
8. Automatic build triggered after a GitHub commit.

## 11. Conclusion

This project provided practical experience in implementing a basic CI/CD pipeline using Jenkins and Docker.

It demonstrated how code changes can be automatically detected, built, tested, and deployed through an automated pipeline.
