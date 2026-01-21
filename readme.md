# Jenkins CI CD pipeline for flask application

In this task we have to create a CI/CD pipeline using Jenkins

## Requirements:

### 1. Setup:
- Install Jenkins on a virtual machine or use a cloud-based Jenkins service.
- Configure Jenkins with Python and any necessary libraries.

**Implementation:**
- I have used Jenkins hosted on my local machine

![Jenkins Setup](screenshots/Picture42.png)



![Python Configuration](screenshots/Picture43.png)

---
- Configured Python on my machine as it was already present in my machine

![GitHub Fork](screenshots/Picture44.png)


### 2. Source Code:
- Fork the provided Python web application repository on GitHub (provide a link to a sample Python web application repository).
- Clone the forked repository into your Jenkins server.

**Implementation:**
- I have forked Python code and flask app from Prashant's Github Repo

![Git Clone](screenshots/Picture45.png)


- Cloned this repo in my machine using Git

![Jenkinsfile Creation](screenshots/Picture46.png)


---

### 3. Jenkins Pipeline:
- Create a Jenkinsfile in the root of your Python application repository.


![Jenkinsfile Content](screenshots/Picture47.png)
![Jenkinsfile Details](screenshots/Picture48.png)

![Pipeline Configuration](screenshots/Picture49.png)

- Define a pipeline with the following stages:
  - Build: Install dependencies using pip.
  - Test: Run unit tests using a testing framework like pytest.
  - Deploy: If tests pass, deploy the application to a staging environment.


![Pipeline Stages](screenshots/Picture50.png)
![Pipeline Build](screenshots/Picture51.png)
![Build Process 1](screenshots/Picture52.png)

**Build Execution:**

Flask Test was name of my Python web application after doing the steps above I performed the build as it can seen in below screenshots


![Build Process 2](screenshots/Picture53.png)


---

### 4. Triggers:
- Configure the pipeline to trigger a new build whenever changes are pushed to the main branch of the repository.

**Implementation:**
- I have used Webhook which can help in Trigger the build whenever change is pushed in main branch of repo.
![Build Process 3](screenshots/Picture54.png)



---

### 5. Notifications:
- Set up a notification system to alert via email when the build process fails or succeeds.

![Webhook Configuration 1](screenshots/Picture55.png)
![Webhook Configuration 2](screenshots/Picture56.png)
![Webhook Configuration 3](screenshots/Picture57.png)
![Webhook Configuration 4](screenshots/Picture58.png)

![Email Notification Setup 1](screenshots/Picture59.png)


**Email Confirmation:**

This is confirmation which I received on my mail after the build was successful.
![Email Notification Setup 2](screenshots/Picture60.png)




---

---

# GitHub Actions CI/CD Pipeline Flask App

## Requirements:

### 1. Setup:
- Use a provided Python application repository on GitHub (provide a link to a sample Python application repository).
- Ensure the repository has a main branch and a staging branch.

![Email Notification Setup 3](screenshots/Picture61.png)
![Email Notification Setup 4](screenshots/Picture62.png)



---

### 2. GitHub Actions Workflow:
- Create a .github/workflows directory in your repository.
- Inside the directory, create a YAML file to define the workflow.


![Email Notification Setup 5](screenshots/Picture63.png)
![Email Notification Setup 6](screenshots/Picture64.png)
![Email Confirmation](screenshots/Picture65.png)

![Workflow YAML](screenshots/Picture69.png)

---

### 3. Workflow Steps:
- Define a workflow that performs the following jobs:
  - Install Dependencies: Install all necessary dependencies for the Python application using pip.
  - Run Tests: Execute the test suite using a framework like pytest.
  - Build: If tests pass, prepare the application for deployment.
  - Deploy to Staging: Deploy the application to a staging environment when changes are pushed to the staging branch.
  - Deploy to Production: Deploy the application to production when a release is tagged.
  ![GitHub Repository Setup 1](screenshots/Picture66.png)

  ![GitHub Repository Setup 2](screenshots/Picture67.png)
  ![Workflow Directory](screenshots/Picture68.png)


![Workflow Steps 1](screenshots/Picture70.png)
![Workflow Steps 2](screenshots/Picture71.png)

**Note:** Dependencies were not needed install as python was already in my machine.

![Workflow YAML](screenshots/Picture69.png)

---

### 4. Environment Secrets:
- Use GitHub Secrets to store sensitive information required for deployments (e.g., deployment keys, API tokens).

![GitHub Secrets Configuration](screenshots/Picture52.png)

---

## Summary

This documentation covers the complete CI/CD pipeline implementation for a Flask application using both Jenkins and GitHub Actions, with proper webhook triggers, email notifications, and automated deployment workflows.
