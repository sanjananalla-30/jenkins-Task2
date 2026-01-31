# Jenkins CI/CD Pipeline – Automated Deployment

## 📌 Project Overview
This project demonstrates the implementation of a **CI/CD pipeline using Jenkins** to automate the deployment of a simple web application.  
The pipeline ensures that every code change pushed to GitHub is automatically fetched, built, and deployed without manual intervention.

This project was created as part of **Internship Task – 2 (CI/CD Pipeline Setup)**.

---

## 🎯 Objective
To build a working CI/CD pipeline using **Jenkins** that:
- Integrates with GitHub
- Automatically triggers on code changes
- Deploys the application automatically

---

## 🛠️ Tools & Technologies Used
- **Jenkins** – CI/CD automation tool  
- **Git & GitHub** – Version control and source code management  
- **HTML** – Simple web application  
- **Jenkinsfile** – Pipeline as Code  

---

## 🔄 CI/CD Pipeline Workflow
1. Developer pushes code changes to the GitHub repository  
2. GitHub triggers Jenkins (via webhook/manual trigger)  
3. Jenkins clones the repository  
4. Jenkins executes pipeline stages defined in the Jenkinsfile  
5. Application is deployed automatically  
6. Updated output is available without manual deployment  

---

## ⚙️ Pipeline Configuration
The pipeline is defined using a **Jenkinsfile**, which includes stages for:
- Source code checkout
- Build (not required for static HTML)
- Automated deployment

This approach follows **industry best practices** by maintaining pipeline configuration as code.

---

## 🚀 Automated Deployment Demonstration
Any change made to the `index.html` file and pushed to GitHub automatically triggers the Jenkins pipeline and updates the deployed application.  
This confirms successful **Continuous Integration and Continuous Deployment (CI/CD)**.

---

## 📄 Demonstration Document
A detailed PDF containing pipeline execution screenshots and automated deployment proof is available here:

📎 `docs/DEMONSTRATION.pdf`

---

## ✅ Outcome
- Successfully implemented a Jenkins CI/CD pipeline  
- Automated deployment achieved  
- Manual deployment eliminated  
- Demonstrated real-world DevOps workflow  

---

## 👤 Author
**Sanjana**  
DevOps Intern Applicant
