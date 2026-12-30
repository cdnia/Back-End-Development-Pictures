# Back-End-Development-Pictures

A Flask-based RESTful microservice for managing picture URLs and associated
event metadata for the IBM Back-end Application Development Capstone Project.

## Environment Setup

- Repository created from the provided template.
- Environment initialized using `bin/setup.sh`.
- Python version: 3.9.x
- Virtual environment: backend-pics-venv

The provided setup script creates the virtual environment at `~/venv`.

## Overview

The service exposes REST API endpoints for listing, creating, retrieving,
updating, and deleting picture records. Each record contains a picture URL
and metadata describing the associated event.

The initial dataset is loaded from `backend/data/pictures.json` and stored
in memory for the lifetime of the application process.

## API Endpoints

| Method | Endpoint | Description | Success status |
|--------|----------|-------------|----------------|
| GET | `/health` | Check service availability | 200 OK |
| GET | `/count` | Count picture records | 200 OK |
| GET | `/picture` | List all pictures | 200 OK |
| POST | `/picture` | Create a picture record | 201 Created |
| GET | `/picture/<id>` | Retrieve a picture by ID | 200 OK |
| PUT | `/picture/<id>` | Update an existing picture | 200 OK |
| DELETE | `/picture/<id>` | Delete a picture | 204 No Content |

Duplicate picture creation returns HTTP 302, as specified by the course's
API contract. Requests for nonexistent picture IDs return HTTP 404.

## Running the Service

From the project root, start the Flask development server:

```bash
FLASK_APP=app python -m flask run --debugger --reload
```

The development server is available locally on port 5000.

## Testing

Run the supplied automated test suite:

```bash
python -m pytest
```

## Data Persistence

The service maintains records in memory. Changes made through the API
are reset when the application process restarts.
