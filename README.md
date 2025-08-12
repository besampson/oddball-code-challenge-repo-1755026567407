# oddball-code-challenge-repo-1755026567407

# Coding Challenge

## Problem Description
You are tasked with creating a CI/CD pipeline for a sample application that will be deployed to an AWS environment. This pipeline should automate the build, test, and deployment processes, leveraging GitHub Actions for CI/CD, Terraform for infrastructure as code, and Ansible for provisioning.

Your goal is to create a GitHub repository that contains the following components:

1. A sample application (simple Node.js app).
2. A GitHub Actions workflow file that defines the CI/CD pipeline.
3. Terraform scripts to provision an AWS ECS environment.
4. An Ansible playbook to configure the application on the server.

## Requirements
- The CI/CD pipeline should:
  - Trigger on push to the main branch.
  - Build the application using Docker.
  - Run unit tests.
  - Deploy the application to an AWS ECS cluster.
  
- The Terraform scripts should:
  - Create an ECS cluster.
  - Create an RDS instance for the application.
  - Set up security groups and IAM roles required for the ECS tasks.

- The Ansible playbook should:
  - Install necessary packages.
  - Deploy the application to the ECS service.

## Technical Specifications
- **Language**: JavaScript (Node.js for the sample application)
- **Infrastructure as Code**: Terraform
- **Configuration Management**: Ansible
- **CI/CD**: GitHub Actions
- **Containerization**: Docker
- **AWS Service**: ECS, RDS

## Evaluation Criteria
- Correctness: The application must build and deploy successfully.
- Automation: The CI/CD pipeline must run automatically upon code changes.
- Code Quality: Code should follow best practices for maintainability and readability.
- Documentation: Clear documentation on how to run the CI/CD pipeline and deploy the application.

## Submission Instructions
1. Create a new GitHub repository with the above components.
2. Ensure that the repository is properly structured and includes a README file with instructions on how to set up and run the CI/CD pipeline.
3. Commit your changes and push them to the main branch.
4. Submit the link to your GitHub repository for review.

---

## Starter Code Files

### 1. Sample Application (app.js)

```javascript
const express = require('express');
const app = express();
const PORT = process.env.PORT || 3000;

app.get('/', (req, res) => {
    res.send('Hello World! This is the sample application.');
});

app.listen(PORT, () => {
    console.log(`Server is running on port ${PORT}`);
});
```

### 2. Dockerfile

```dockerfile
# Use the official Node.js image
FROM node:14

# Set the working directory
WORKDIR /usr/src/app

# Copy package.json and install dependencies
COPY package*.json ./
RUN npm install

# Copy the rest of the application code
COPY . .

# Expose the application port
EXPOSE 3000

# Command to run the application
CMD ["node", "app.js"]
```

### 3. GitHub Actions Workflow (ci-cd.yml)

```yaml
name: CI/CD Pipeline

on:
  push:
    branches:
      - main

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout code
        uses: actions/checkout@v2

      - name: Set up Node.js
        uses: actions/setup-node@v2
        with:
          node-version: '14'
          
      - name: Install dependencies
        run: npm install

      - name: Run tests
        run: npm test

      - name: Build Docker image
        run: docker build . -t sample-app

      - name: Push Docker image
        run: docker push sample-app
```

### 4. Terraform Script (main.tf)

```hcl
provider "aws" {
  region = "us-east-1"
}

resource "aws_ecs_cluster" "sample_cluster" {
  name = "sample-cluster"
}

resource "aws_rds_instance" "sample_db" {
  identifier = "sample-db"
  engine     = "mysql"
  instance_class = "db.t2.micro"
  allocated_storage = 20
  username      = "admin"
  password      = "Password123!"
  db_name       = "sampledb"
  skip_final_snapshot = true
}

resource "aws_security_group" "ecs_security_group" {
  name_prefix = "ecs_sg_"
}
```

### 5. Ansible Playbook (deploy.yml)

```yaml
---
- hosts: all
  become: yes
  tasks:
    - name: Install Node.js
      apt:
        name: nodejs
        state: present

    - name: Deploy application
      copy:
        src: /path/to/your/app/
        dest: /usr/src/app/
    
    - name: Start application service
      command: node /usr/src/app/app.js
```

**Note**: Bugs are intentionally included in the starter files. Your task is to identify and fix them to ensure the successful deployment and operation of the application. Good luck!