# Spring Boot Application — DevOps Deployment

<p align="center">
  <img src="https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white" />
  <img src="https://img.shields.io/badge/Spring_Boot-6DB33F?style=for-the-badge&logo=springboot&logoColor=white" />
  <img src="https://img.shields.io/badge/Maven-C71A36?style=for-the-badge&logo=apachemaven&logoColor=white" />
  <img src="https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white" />
  <img src="https://img.shields.io/badge/AWS-232F3E?style=for-the-badge&logo=amazonaws&logoColor=white" />
  <img src="https://img.shields.io/badge/Nginx-009639?style=for-the-badge&logo=nginx&logoColor=white" />
</p>

## Overview

A Spring Boot REST API application deployed on AWS EC2 using an automated CI/CD pipeline.

The project demonstrates application deployment, Linux service management, reverse proxy configuration, and HTTPS setup using free TLS certificates.

## Technology Stack

| Category | Technologies |
|---|---|
| Backend | Java, Spring Boot, Spring MVC |
| Build | Maven |
| Testing | JUnit |
| CI/CD | GitHub Actions |
| Cloud | AWS EC2 |
| Web Server | Nginx |
| Process Management | Linux systemd |
| DNS & HTTPS | DuckDNS, Let's Encrypt, Certbot |

## Architecture

```text
       Developer
           |
           v
        GitHub
           |
           v
    GitHub Actions
           |
      Build & Test
           |
    Automated Deploy
           |
           v
       AWS EC2
           |
           v
         Nginx
    Reverse Proxy
           |
           v
     Spring Boot
        REST API
```

## DevOps Implementation

- **CI/CD Pipeline:** Automated Maven build, testing, and deployment using GitHub Actions.
- **AWS Deployment:** Hosted the application on an Ubuntu EC2 instance.
- **Process Management:** Configured systemd to manage the application lifecycle and restart it after failures.
- **Reverse Proxy:** Configured Nginx to route incoming web requests to the Spring Boot application.
- **HTTPS:** Enabled encrypted communication using Let's Encrypt and Certbot.
- **Network Security:** Separated public web access from the application's internal listening interface.

## Application Features

- RESTful APIs for driver and car management.
- Layered application architecture.
- Request and response DTOs.
- Swagger/OpenAPI documentation.
- Authentication and authorization.

## Run Locally

**Prerequisites**
- Java
- Maven

**Build and test**

```bash
./mvnw clean verify
```

**Run the application**

```bash
./mvnw spring-boot:run
```

**API documentation**

```text
http://localhost:8080/swagger-ui.html
```

## Future Improvements

- Application health checks and deployment rollback.
- Prometheus and Grafana monitoring.
- Centralized application logging.
- Docker containerization.
- Kubernetes deployment.

