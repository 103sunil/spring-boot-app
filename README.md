# Spring Boot Application – DevOps Deployment

A Spring Boot REST API deployed on AWS EC2 using automated CI/CD, Linux service management, Nginx reverse proxy, and HTTPS.

This project demonstrates the practical implementation of DevOps practices for building, deploying, securing, and operating a Java application.

## Technology Stack

- **Backend:** Java 17, Spring Boot, Spring MVC
- **Build & Testing:** Maven, JUnit 5
- **CI/CD:** GitHub Actions
- **Cloud:** AWS EC2
- **Operating System:** Ubuntu Linux
- **Web Server:** Nginx
- **Process Management:** systemd
- **DNS:** DuckDNS
- **HTTPS:** Let's Encrypt, Certbot

## Architecture

```text
Developer
    |
    v
GitHub Repository
    |
    v
GitHub Actions
(Build & Test)
    |
    v
Automated Deployment
    |
    v
AWS EC2 (Ubuntu)
    |
    v
Nginx (HTTPS / Reverse Proxy)
    |
    v
Spring Boot Application
```

## DevOps Implementation

### CI/CD with GitHub Actions
- Automated application build and verification.
- Maven-based packaging.
- Artifact management.
- Automated deployment to AWS EC2.
- Application restart after deployment.

### Linux Process Management
- Configured systemd to manage the Spring Boot application.
- Enabled automatic service startup.
- Configured service restart behavior.
- Application log inspection using journalctl.

### Nginx Reverse Proxy
- Configured Nginx as the public entry point.
- Forwarded incoming requests to the Spring Boot application.
- Restricted direct public access to the backend application port.

### HTTPS and Security
- Configured a custom DNS hostname.
- Implemented HTTPS using Let's Encrypt.
- Managed TLS certificates using Certbot.
- Configured HTTP-to-HTTPS redirection.
- Used GitHub Secrets for deployment credentials.

## Application Features

The application provides REST APIs for driver and car management.

- Driver management
- Car management
- RESTful API endpoints
- API documentation using Swagger UI
- Authentication and authorization

## Run Locally

**Prerequisites:** Java 17 and Maven.

Build:

```bash
./mvnw clean verify
```

Run:

```bash
./mvnw spring-boot:run
```

Or execute the packaged JAR:

```bash
java -jar target/myapp_server-0.0.1-SNAPSHOT.jar
```

## Future Improvements

- Application health checks and deployment rollback.
- Prometheus and Grafana monitoring.
- Centralized logging.
- Docker containerization.
- Kubernetes orchestration.
