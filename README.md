# FlaskAuthApp

## Assignment: Fix Registration Validation Bug & Deploy

### Problem Statement

In the current FlaskAuthApp, if the user submits the registration form without filling Name, Email, or Password, the form is submitted successfully even when these fields are empty.

This is incorrect behavior. The task is to identify and fix this bug, push the updated project to GitHub, and deploy it on Render.

---

## Tasks

### Task 1: Fix the Bug (Backend Validation – Mandatory)

Implement proper validation in the `/register` route.

**Validation Requirements:**
1. Name should not be empty
2. Email should not be empty
3. Password should not be empty
4. Email should be unique (if already registered, show error message)
5. Password should be at least 6 characters

If validation fails, show a proper error message.

> Note: Only using `required` attribute in HTML is NOT enough. Server-side validation in Flask is mandatory.

### Task 2: Push Updated Project to GitHub

- Repository must be Public
- README.md must be updated

### Task 3: Deploy on Render

**Deployment Requirements:**
- App must run without error
- Registration validation must work on deployed version
- Live URL must be accessible

### Task 4: Submit Details

Submit the following in the provided Google Form:
- Full Name
- Roll Number
- Section
- GitHub Repository URL
- Render Deployed URL
