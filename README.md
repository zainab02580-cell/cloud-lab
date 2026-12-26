# Cloud Lab - Containerized Nginx Web Server

My first hands-on Cloud & DevOps lab project built on Ubuntu Linux (WSL2) and Docker.

## What I Built
- Configured a Linux development environment on Ubuntu
- Packaged a custom static web page inside a lightweight nginx:alpine Docker container
- Built and deployed the container locally on port 8080

## How to Run It
    docker build -t zainab-web .
    docker run -d -p 8080:80 zainab-web
