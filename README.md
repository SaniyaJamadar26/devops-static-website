# AWS S3 Static Website Hosting with GitHub Actions CI/CD

## Project Overview
This project demonstrates how to host a static website on AWS S3 and automate website deployment using GitHub Actions.

The website is built using HTML and CSS. Whenever code is pushed to the GitHub repository, GitHub Actions automatically deploys the updated files to AWS S3.

## Technologies Used
- HTML
- CSS
- Git
- GitHub
- GitHub Actions
- AWS S3
- AWS IAM
- OpenID Connect (OIDC)

## Architecture
1. Created a static website using HTML and CSS.
2. Created an S3 bucket and enabled static website hosting.
3. Created an IAM role with permissions to deploy files to S3.
4. Configured GitHub OIDC for secure authentication with AWS.
5. Created a GitHub Actions workflow for automated deployment.
6. Pushed code changes to GitHub.
7. Verified automatic deployment and website updates.

## CI/CD Workflow
Developer → GitHub Repository → GitHub Actions → AWS IAM Role (OIDC) → Amazon S3 → Live Website

## Key Learnings
- Static website hosting using Amazon S3.
- Git version control and GitHub repository management.
- CI/CD automation using GitHub Actions.
- Secure AWS authentication using OIDC.
- IAM roles and permissions.
- Automated deployment verification.

## Project Outcome
Successfully implemented an automated CI/CD pipeline to deploy a static website to AWS S3 whenever changes are pushed to the GitHub repository.

## Website Preview

![My AWS S3 Website](website-screenshot.png)