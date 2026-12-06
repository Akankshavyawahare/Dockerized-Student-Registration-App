# Dockerized Student Registration App

A full-stack student registration application built using React.js, Spring Boot, MariaDB, and Docker.

## Technologies Used

- Frontend: React.js
- Backend: Spring Boot
- Database: MariaDB
- Containerization: Docker
- Version Control: Git and GitHub

## Project Architecture

- React frontend runs using Nginx.
- Spring Boot backend provides REST APIs.
- MariaDB stores student registration data.
- Docker containers communicate through a custom Docker network.

## API Endpoints

- GET /api/users
- POST /api/register
- DELETE /api/users/{id}
- GET /api/health

## Docker Images

- student-frontend
- student-backend
- my-mariadb

## Project Structure

- backend/ - Spring Boot application and Dockerfile
- frontend/ - React application and Dockerfile

## Author

Akanksha Vyawahare
