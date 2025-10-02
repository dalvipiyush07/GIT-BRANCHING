# Git Branching Demo - Complete Workflow

### Repository Overview

This repository `branch-demo` demonstrates a complete Git workflow including cloning, creating multiple HTML files, linking them together, and merging changes.



# 📋 Step-by-Step Process

 ## 1. GitHub Repository Creation

![](./img/git.png)

**Repository Name:**  `branch-demo`

**Created with initial** `README.md`

**Main branch as default**

## 2. Cloning the Repository

![](./img/clone.png)

```bash
git clone https://github.com/dalvipiyush07/branch-demo.git
cd branch-demo
```
## 3. File Structure in VS Code

**Created the following HTML files:**

## `index.html` **- Main homepage**
![](./img/index.png)

## `about.html` **- About page**
![](./img/about.png)

## `contact.html` **- Contact page**
![](./img/contact.png)

## `login.html` **- Login page**
![](./img/login.png)

 ## 4. Initial File Setup



### Code in `index.html`

```bash
<!DOCTYPE html>
<html>
<head>
    <title>Welcome to Our Website</title>
</head>
<body>
    <h1>Welcome to Our Website</h1>
    <p>This is the main homepage</p>
    <a href="about.html">About Us</a>
    <a href="contact.html">Contact Us</a>
    <a href="login.html">Login</a>
</body>
</html>
```
## **🔧 Git Commands Used**
### Adding Files to Staging Area
```bash
# Add individual files
git add index.html
git add about.html
git add contact.html
git add login.html

# Or add all files at once
git add .
```
### Committing Changes
```bash
git commit -m "Initial commit: Added basic HTML structure"
```
## **Creating Anchor Links Between Files**

**In** `index.html:`
```bash
<nav>
    <a href="about.html">About Us</a> |
    <a href="contact.html">Contact Us</a> |
    <a href="login.html">Login</a>
</nav>
```
**In** `about.html:`
```bash
<nav>
    <a href="index.html">Home</a> |
    <a href="contact.html">Contact Us</a> |
    <a href="login.html">Login</a>
</nav>
```
## **Branching and Merging Commands**
**Creating Feature Branches**
```bash
# Create branch for contact form
git checkout -b feature-contact-form

# Create branch for login functionality
git checkout -b feature-login-system
```
**Making Changes in Branches**
```bash
# Make changes and commit
git add .
git commit -m "Added navigation menu to all pages"

# Switch to contact branch
git checkout feature-contact-form
git add contact.html
git commit -m "Enhanced contact form with validation"
```
**Merging Branches**
```bash
# Switch to main branch
git checkout main

# Merge contact form feature
git merge feature-contact-form -m "Merge contact form feature"

# Merge login feature
git merge feature-login-system -m "Merge login system feature"
```

## 📁 Final Project Structure
```bash
branch-demo/
├── index.html      (Main page with links to all other pages)
├── about.html      (About us page)
├── contact.html    (Contact form page)
├── login.html      (Login page)
└── README.md       (Project documentation)
```
## 🔗 Navigation Flow
**`index.html` → Links to `about.html`, contact.html, login.html**

**`about.html` → Links back to `index.html` and other pages**

**`contact.html` → Links back to `index.html` and other pages**

**`login.html` → Links back to `index.html` and other pages**

## 💡 Key Git Concepts Demonstrated

**1.Repository Cloning - Getting code from GitHub**

**2.File Management - Creating and organizing multiple HTML files**

**3.Staging Changes - Using `git add` to prepare files for commit**

**4.Committing - Saving changes to repository history**

**5.Branching - Working on features in isolation**

**6.Merging - Combining feature work into main branch**

**7.Navigation - Creating interconnected web pages**

## 🚀 Getting Started

**To recreate this project:**

**1.Clone the repository**

**2.Create individual HTML files**

**3.Add navigation links between them**

**4.Use Git commands to manage changes**

**5.Practice branching and merging workflows**

**This project demonstrates a complete web development workflow using Git for version control, showing how multiple pages can be developed independently and merged together seamlessly.**


