# Django Notes App — DevOps Project

## Project Overview

This project demonstrates the containerization, deployment, and management of an existing Django Notes application using DevOps tools and practices.

The primary focus is infrastructure configuration, container orchestration, networking, database persistence, and deployment troubleshooting.

## Technologies Used

- Docker
- Docker Compose
- NGINX
- Gunicorn
- Django
- MySQL
- AWS EC2
- Ubuntu Linux
- Git and GitHub

## Architecture

```text
User / Browser
       |
       v
NGINX (Port 80)
       |
       v
Gunicorn + Django (Port 8000)
       |
       v
MySQL (Port 3306)
       |
       v
Persistent Database Storage
```

All three containers communicate through a shared Docker bridge network named `notes-app`.

## DevOps Implementation

- Multi-container orchestration using Docker Compose.
- NGINX reverse proxy configuration.
- Gunicorn WSGI application server.
- MySQL persistent storage using bind mounts.
- Container networking and internal DNS.
- Environment-based database configuration.
- Container health checks and restart policies.
- Sensitive file exclusion using `.gitignore` and `.dockerignore`.

## Deployment Instructions

This repository contains deployment configurations and documentation. The original application source code and Dockerfiles are required separately.

### 1. Clone the original application

```bash
git clone https://github.com/LondheShubham153/django-notes-app.git
```

### 2. Prepare the configuration

Copy the following files from this DevOps repository into the cloned application's root directory:

- docker-compose.yml
- .dockerignore
- .gitignore
- .env.example

### 3. Configure environment variables

From the application directory:

```bash
cp .env.example .env
```

Replace the placeholder database password with a suitable password. For an existing database, use its configured credentials.

### 4. Create the Docker network

```bash
docker network create notes-app
```

Skip this command if the network already exists.

### 5. Build and start the application

```bash
docker compose up --build -d
```

### 6. Verify container status

```bash
docker compose ps
```

### 7. Test the application

```bash
curl -I http://localhost:80
```

## Troubleshooting and Lessons Learned

| Issue | Resolution |
|---|---|
| Undefined Docker network | Declared the existing network using `external: true`. |
| Port 80 already allocated | Identified and stopped the conflicting container. |
| MySQL file permission error during build | Excluded database files using `.dockerignore`. |
| Hardcoded database credentials | Replaced credentials with environment variables. |
| Sensitive files tracked by Git | Updated `.gitignore` and removed files from Git tracking. |
| Obsolete Compose version warning | Removed the deprecated version attribute. |

## Deployment Validation

The deployment was tested on an Ubuntu server.

- NGINX returned HTTP 200 OK.
- Django successfully connected to MySQL.
- All Django database migrations were applied.
- Docker Compose configuration validation passed.

## Future Improvements

- Jenkins CI/CD pipeline.
- Automated Docker image builds.
- Infrastructure provisioning using Terraform.
- Configuration management using Ansible.
- Monitoring using Prometheus and Grafana.
- Kubernetes deployment.
- HTTPS and container security scanning.

## Credits

Original application by Shubham Londhe.

Original repository:
https://github.com/LondheShubham153/django-notes-app

This portfolio project focuses on DevOps implementation, deployment configuration, troubleshooting, and infrastructure documentation. The original application source code is not included in this repository.
