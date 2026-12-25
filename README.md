# CloudGuard AI

AI-Powered DevOps Configuration Reviewer

## Overview

CloudGuard AI is an AI-powered configuration review
agent developed as part of the Google Cloud Arcade
Build-a-thon (Evaluator Path).

It analyzes Dockerfiles and Kubernetes YAML
configurations to identify security risks,
misconfigurations, and optimization opportunities.

## Features

- AI-powered Dockerfile analysis
- Kubernetes YAML configuration review
- Configuration health score out of 100
- Security risk identification
- Configuration optimization recommendations
- AI-generated improved configurations
- Customized dark-themed web interface
- Cloud-based serverless deployment

## Technologies Used

| Technology | Purpose |
|---|---|
| Google Cloud Platform | Cloud infrastructure |
| Cloud Run | Serverless application deployment |
| Gemini AI | AI-powered configuration analysis |
| Vertex AI | AI model integration |
| Python | Backend development |
| Flask | Web application framework |
| Docker | Application containerization |
| Kubernetes YAML | Configuration analysis |
| HTML and CSS | User interface |


## System Architecture

```mermaid
flowchart TD
    A[User / Web Browser] --> B[Google Cloud Run]
    B --> C[Docker Container]
    C --> D[Python Flask Application]
    D --> E[Vertex AI - Gemini Model]
    E --> F[AI Configuration Analysis]
    F --> G[Health Score]
    F --> H[Security Findings]
    F --> I[Optimized Configuration]
    G --> J[Web Interface]
    H --> J
    I --> J
```


The containerized Flask application is hosted
on Google Cloud Run.

## How It Works

1. The user submits a Dockerfile or Kubernetes YAML.
2. The Flask backend processes the configuration.
3. Gemini AI analyzes the submitted configuration.
4. The agent identifies security risks and issues.
5. A configuration health score is generated.
6. An optimized configuration is presented to the user.

## Example Analysis

### Dockerfile

The agent can identify:

- Unpinned base images
- Containers running as root
- Inefficient Docker layer caching
- Dependency management issues

### Kubernetes YAML

The agent can identify:

- Privileged containers
- Missing CPU and memory resource limits
- Missing liveness and readiness probes
- Insecure container security contexts
- Unpinned container image tags

## Project Structure

```text
cloudguard-ai/
├── main.py
├── Dockerfile
├── requirements.txt
├── .gitignore
└── README.md
```

## Deployment

The application was deployed using Google Cloud Run,
with Google Cloud Build and Artifact Registry
supporting the container build and deployment process.

## Project Screenshots

### CloudGuard AI Dashboard

![CloudGuard AI Dashboard](dashboard.png)

## Project Demo

[Watch CloudGuard AI Demo](https://drive.google.com/file/d/1cla1vJt3tHhx-T2nY_sScFt-el3eu7bW/view?usp=sharing)

## Learning Outcomes

- Google Cloud infrastructure and deployment
- Serverless application hosting
- AI model integration
- Docker containerization
- Kubernetes configuration fundamentals
- DevOps security best practices
- Cloud IAM and service permissions

## Limitations

AI-generated recommendations require manual review
and testing before production use.

The configuration health score is an AI-generated
assessment, not a certified security audit.

## Acknowledgements

Developed using the Google Cloud Arcade Build-a-thon
Evaluator starter template, with customization for
DevOps configuration review.

## Author

Deekshal S Kulal

- GitHub: https://github.com/Deekshal11
- LinkedIn: https://www.linkedin.com/in/deekshal-kulal/

