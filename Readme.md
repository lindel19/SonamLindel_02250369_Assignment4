# DSO101 Assignment IV  
## Continuous Integration and Continuous Deployment (CI/CD)

### Student Name: Sonam Lindel
### Student Number: 02250369
### Date of Submission: 13th May 2026

---

# 1. Introduction
This project was developed for Assignment IV of the DSO101 module. The objective was to build a simple web application and implement a Continuous Integration and Continuous Deployment (CI/CD) pipeline using GitHub Actions and Render.com.

---

# 2. Project Overview
I developed a Static Website (Option A) using HTML and CSS. This project demonstrates the automated software lifecycle where pushing code to GitHub triggers a build verification through GitHub Actions and an automatic deployment to Render.

---

# 3. Technologies Used
* HTML5 & CSS3: For the application frontend.
* Git: For local version control.
* GitHub: For remote source code management.
* GitHub Actions: For CI/CD automation workflows.
* Render.com: For cloud hosting and automated deployment.

---

# 4. Implementation Steps

### Step 1: Basic Application Development
I created an index.html file at the root of the repository containing the required "Hello DevOps!" message and my student details.

### Step 2: GitHub Repository Setup
I initialized the project with Git and pushed it to a new repository on GitHub using the following commands:
git init
git add .
git commit -m "first commit"
git branch -M main
git remote add origin https://github.com/sonamlindel19/DSO101_Assignment_4.git
git push -u origin main

### Step 3: CI/CD Workflow (GitHub Actions)
I implemented a workflow file at .github/workflows/deploy.yml. This automation ensures that every time code is pushed to the main branch, GitHub runs a "Dummy step" to verify the push is successful.

### Step 4: Deployment on Render
I connected my GitHub repository to Render.com as a Static Site. Render is configured to pull the code directly from the repository root and host it live.

---

# 5. Problems Faced & Solutions

* Problem: Render "Not Found" Error.
* Solution: Ensured index.html was at the repository root so Render could locate it.
* Problem: Workflow Failure.
* Solution: Fixed the YAML indentation and folder naming for the .github/workflows directory.

---

# 6. Learning Outcomes
Through this assignment, I learned:
* How to automate deployment tasks using GitHub Actions.
* The importance of folder structure in web deployment.
* How to bridge the gap between local development and live cloud production.

---

# 7. Deployment Links
* GitHub Repository: https://github.com/sonamlindel19/DSO101_Assignment_4
* Live Deployed URL: https://sonamlindel-02250369-assignment4.onrender.com

---

# 9. Screenshots
![alt text](image.png)
![alt text](image-1.png)
![alt text](image-2.png)
![alt text](image-3.png)
![alt text](image-4.png)