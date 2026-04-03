# Docker → ECR → ECS Deployment Project

## Overview
A containerized Python Flask web application deployed to AWS ECS Fargate using Docker and Amazon ECR.

## Architecture
EC2 (Docker build) → Amazon ECR (image storage) → Amazon ECS Fargate (container deployment)

## Technologies Used
- Python / Flask
- Docker
- Amazon ECR (Elastic Container Registry)
- Amazon ECS (Elastic Container Service)
- AWS Fargate
- IAM Roles

## Steps Taken
1. Built a Python Flask web application
2. Wrote a Dockerfile to containerize the app
3. Built and tested the Docker image locally on EC2
4. Created an ECR repository and pushed the image
5. Created an ECS cluster, task definition, and service
6. Deployed the container on Fargate and accessed it via public IP

## Result
Flask app successfully running live on AWS ECS Fargate, accessible via public IP on port 5000.
