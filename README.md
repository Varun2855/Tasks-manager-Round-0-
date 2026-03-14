# Notes/Tasks App

A FastAPI backend that allows users to securely store and manage personal notes.  
The system uses JWT authentication so each user can only access their own data.

This project demonstrates a backend with auth, database interaction, and RESTful API design.

---

## Features

- User registration and login
- JWT-based authentication
- Role-based access control (RBAC)
- CRUD operations for notes/tasks
- PostgreSQL database integration
- Input validation using Pydantic
- API documentation with Swagger (`/docs`)
- Basic frontend UI to interact with APIs

---

## Tech Stack

- FastAPI
- PostgreSQL
- SQLAlchemy
- Pydantic
- OAuth2 + JWT
- Uvicorn
- HTML + JavaScript (frontend)

---

## Project Structure
auth/ authentication routes and utilities
tasks/ CRUD API for tasks/notes
database.py database configuration
models.py SQLAlchemy models
main.py FastAPI application entry point
frontend/ simple UI for testing APIs

## Running
Install dependencies:
pip install -r requirements.txt


---

## Scalability Notes

- Stateless JWT authentication allows horizontal scaling.
- Modular routers make it easy to add new services.
- Background workers and caching (e.g., Redis) can be added for higher workloads.

