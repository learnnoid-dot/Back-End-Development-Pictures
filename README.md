# Back-End-Development-Pictures

A Flask-based RESTful microservice designed to manage picture metadata for a band management capstone application. This service provides CRUD endpoints (`/health`, `/count`, `/picture`, and `/picture/<id>`), automated testing with PyTest, containerization with Docker, and cloud deployment support via IBM Cloud Code Engine.

## Features

- **Health & Status Monitoring:** `/health` and `/count` endpoints for service health checks and record counting.
- **Full CRUD REST API:** Create, retrieve, update, and delete picture records via JSON payloads.
- **Automated Testing:** Comprehensive test suite using `pytest` covering all API routes and status codes.
- **Cloud-Ready:** Includes `Dockerfile` configuration for deployment on IBM Cloud Code Engine or Kubernetes/OpenShift.

## Project Structure

```text
Back-End-Development-Pictures/
├── backend/
│   ├── __init__.py
│   ├── routes.py          # Flask API route definitions
│   └── data/
│       └── pictures.json  # Picture metadata store
├── tests/
│   ├── conftest.py        # PyTest fixtures and test client setup
│   └── test_api.py        # Unit and integration tests for API endpoints
├── Dockerfile             # Container build instructions
├── requirements.txt       # Python dependencies
└── README.md              # Project documentation
```

## API Endpoints

| Method | Endpoint | Description | Success Status |
| :--- | :--- | :--- | :--- |
| `GET` | `/health` | Check the health status of the service | `200 OK` |
| `GET` | `/count` | Retrieve the total number of pictures | `200 OK` |
| `GET` | `/picture` | Retrieve a list of all pictures | `200 OK` |
| `GET` | `/picture/<id>` | Retrieve a specific picture by ID | `200 OK` |
| `POST` | `/picture` | Add a new picture record | `201 Created` |
| `PUT` | `/picture/<id>` | Update an existing picture record | `200 OK` |
| `DELETE` | `/picture/<id>` | Delete a picture record by ID | `204 No Content` |

## Local Setup & Installation

1. **Clone the repository:**
   ```bash
   git clone https://github.com/<your-github-username>/Back-End-Development-Pictures.git
   cd Back-End-Development-Pictures
   ```

2. **Create and activate a virtual environment:**
   ```bash
   python3 -m venv venv
   source venv/bin/activate
   ```

3. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

4. **Run the Flask application:**
   ```bash
   flask run --reload --debugger
   ```

## Running Automated Tests

Execute the PyTest suite to verify all endpoints (`test_health`, `test_count`, GET, POST, PUT, and DELETE):

```bash
pytest
```

To view verbose test output:

```bash
pytest -v
```

## Cloud Deployment (IBM Cloud Code Engine)

1. **Target your Code Engine project:**
   ```bash
   ibmcloud ce project select --name <your-project-name>
   ```

2. **Deploy the application from source:**
   ```bash
   ibmcloud ce app create --name pictures --build-source . --port 5000
   ```

3. **Verify the deployment:**
   ```bash
   ibmcloud ce app get --name pictures
   ```