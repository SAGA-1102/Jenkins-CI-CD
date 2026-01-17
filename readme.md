# Jenkins CI/CD Pipeline for Flask Application

## Overview
In this task, we have created a CI/CD pipeline using Jenkins for a Python Flask application.

---

## 1. Setup

### Requirements:
- Install Jenkins on a virtual machine or use a cloud-based Jenkins service
- Configure Jenkins with Python and necessary libraries

### Implementation:
I have used Jenkins hosted on my local machine.

![Jenkins Setup](screenshots/Picture42.png)

Configured Python on my machine as it was already present.

![Python Configuration](screenshots/Picture43.png)

---

## 2. Source Code

### Requirements:
- Fork the provided Python web application repository on GitHub
- Clone the forked repository into your Jenkins server

### Implementation:
I have forked Python code and Flask app from Prashant's Github Repo.

![GitHub Fork](screenshots/Picture44.png)

Cloned this repo in my machine using Git.

![Git Clone](screenshots/Picture45.png)

---

## 3. Jenkins Pipeline

### Create Jenkinsfile
Created a Jenkinsfile in the root of the Python application repository.

![Jenkinsfile Creation](screenshots/Picture46.png)
![Jenkinsfile Content](screenshots/Picture47.png)
![Jenkinsfile Details](screenshots/Picture48.png)

### Pipeline Stages
Defined a pipeline with the following stages:
- **Build**: Install dependencies using pip
- **Test**: Run unit tests using a testing framework like pytest
- **Deploy**: If tests pass, deploy the application to a staging environment

![Pipeline Configuration](screenshots/Picture49.png)
![Pipeline Stages](screenshots/Picture50.png)
![Pipeline Setup](screenshots/Picture51.png)

### Build Execution
Flask Test was the name of my Python web application. After completing the above steps, I performed the build as shown in the screenshots below:

![Build Process 1](screenshots/Picture52.png)
![Build Process 2](screenshots/Picture53.png)
![Build Process 3](screenshots/Picture54.png)

---

## 4. Triggers

### Requirements:
Configure the pipeline to trigger a new build whenever changes are pushed to the main branch of the repository.

### Implementation:
I have used Webhook which helps trigger the build whenever a change is pushed to the main branch of the repo.

![Webhook Configuration 1](screenshots/Picture55.png)
![Webhook Configuration 2](screenshots/Picture56.png)
![Webhook Configuration 3](screenshots/Picture57.png)
![Webhook Setup](screenshots/Picture58.png)

---

## 5. Notifications

### Requirements:
Set up a notification system to alert via email when the build process fails or succeeds.

### Implementation:

![Email Notification Setup 1](screenshots/Picture59.png)
![Email Notification Setup 2](screenshots/Picture60.png)
![Email Notification Setup 3](screenshots/Picture61.png)
![Email Notification Setup 4](screenshots/Picture62.png)
![Email Notification Setup 5](screenshots/Picture63.png)
![Email Notification Setup 6](screenshots/Picture64.png)

### Email Confirmation
This is the confirmation I received on my email after the build was successful.

![Email Confirmation](screenshots/Picture65.png)

---

# GitHub Actions CI/CD Pipeline for Flask App

## 1. Setup

### Requirements:
- Use a provided Python application repository on GitHub
- Ensure the repository has a main branch and a staging branch

### Implementation:

![GitHub Repository Setup 1](screenshots/Picture66.png)
![GitHub Repository Setup 2](screenshots/Picture67.png)

---

## 2. GitHub Actions Workflow

### Requirements:
- Create a `.github/workflows` directory in your repository
- Inside the directory, create a YAML file to define the workflow

### Implementation:

![Workflow Directory](screenshots/Picture68.png)
![Workflow YAML](screenshots/Picture69.png)

---

## 3. Workflow Steps

### Requirements:
Define a workflow that performs the following jobs:
- **Install Dependencies**: Install all necessary dependencies for the Python application using pip
- **Run Tests**: Execute the test suite using a framework like pytest
- **Build**: If tests pass, prepare the application for deployment
- **Deploy to Staging**: Deploy the application to a staging environment when changes are pushed to the staging branch
- **Deploy to Production**: Deploy the application to production when a release is tagged

### Implementation:

![Workflow Steps 1](screenshots/Picture70.png)
![Workflow Steps 2](screenshots/Picture71.png)

**Note**: Dependencies were not needed to install as Python was already present on my machine.

---

## 4. Environment Secrets

### Requirements:
Use GitHub Secrets to store sensitive information required for deployments (e.g., deployment keys, API tokens).

### Implementation:

![GitHub Secrets Configuration](screenshots/Picture52.png)

---

## Summary

This documentation covers the complete CI/CD pipeline implementation for a Flask application using both:
1. **Jenkins** - Traditional CI/CD server with webhook triggers and email notifications
2. **GitHub Actions** - Cloud-based CI/CD with workflow automation and environment secrets

Both pipelines successfully automate the build, test, and deployment process for the Python Flask application.
