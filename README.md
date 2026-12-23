# CI/CD Pipeline Using GitHub Actions

## Project Overview
Created an automated CI/CD pipeline using GitHub Actions to build, test, and deploy an HTML and CSS website.

## Technologies Used
- HTML & CSS
- Git & GitHub
- GitHub Actions
- GitHub Pages

## Step-by-Step Implementation

### Step 1: Create Project Directory

```bash
mkdir github-actions-cicd
cd github-actions-cicd
```

### Step 2: Create Application Files

```bash
touch index.html style.css
```

### Step 3: Initialize Git Repository

```bash
git init
git add .
git commit -m "Initial commit"
git branch -M main
```

### Step 4: Connect GitHub Repository

```bash
git remote add origin https://github.com/chetankoshti528/github-actions-cicd.git
git push -u origin main
```

### Step 5: Create GitHub Actions Workflow

```bash
mkdir -p .github/workflows
nano .github/workflows/cicd.yml
```

Add the CI/CD workflow YAML configuration.

### Step 6: Push Workflow to GitHub

```bash
git add .
git commit -m "Add CI/CD workflow"
git push origin main
```

### Step 7: Monitor Pipeline

Open GitHub → Actions and check the Build and Test jobs.

### Step 8: Enable GitHub Pages

Go to Settings → Pages → Build and Deployment.

Select GitHub Actions as the source.

### Step 9: Deploy Application

GitHub Actions automatically deploys the application after successful testing.

### Step 10: Update Application

```bash
git add .
git commit -m "Update website"
git push origin main
```

## Project Links

**GitHub Repository:**  
https://github.com/chetankoshti528/github-actions-cicd

**Live Website:**  
https://chetankoshti528.github.io/github-actions-cicd/

## Result

Successfully implemented an automated CI/CD pipeline using GitHub Actions with automatic build, testing, and deployment.
