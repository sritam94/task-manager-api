# Task-Manager-API

**Secure Spring Boot 3.x REST API for Task Management (Mobile + Web backend)**

## Overview  
Task-Manager-API is a professional back-end service built with Java Spring Boot that supports mobile and web applications to manage user tasks with high performance, security, and maintainable architecture.

## Features  
- Create, Read, Update, Delete (CRUD) operations for tasks  
- Role-based access control (admin, user) via JWT authentication  
- Filter and sort tasks by priority, due date, status  
- Pagination and query optimisation using PostgreSQL  
- Swagger/OpenAPI for frontend team collaboration  
- Docker support (ready for container deployment)  
- CI/CD readiness using GitHub Actions  

## Technology Stack  
- Java 17  
- Spring Boot 3.x  
- PostgreSQL  
- Spring Security (JWT)  
- JPA / Hibernate  
- Docker  
- GitHub Actions  

## Architecture Diagram  
![](architecture-diagram.png)

## Setup Guide  
1. Clone the repo  
2. Configure `application.yml` with database URL & credentials  
3. Build & run using Docker:  
   ```bash
   docker build -t task-manager-api .  
   docker run -p 8080:8080 task-manager-api  
