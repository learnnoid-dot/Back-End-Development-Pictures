# Back-End-Development-Songs

A Flask-based RESTful microservice designed to manage song data for a band management capstone application. This service provides endpoints for health checks (`/health`), retrieving songs (`/song` and `/song/<id>`), updating songs (`PUT /song/<id>`), and deleting songs (`DELETE /song/<id>`), along with containerization and OpenShift deployment support.

## Features

* **Health Monitoring:** `/health` endpoint returning service status (`200 OK`).
* **Song Retrieval:** Fetch all songs or query a specific song by ID or title.
* **Create, Update & Delete:** Full REST operations (`POST`, `PUT`, `DELETE`) for managing song records.
* **Cloud & Container Ready:** Includes a `Dockerfile` for building container images and deploying on OpenShift (`oc new-app` and `oc expose`) or MongoDB-backed environments.

## Project Structure

```text
Back-End-Development-Songs/
├── backend/
│   ├── __init__.py
│   ├── routes.py          # Flask API routes (/health, /song, etc.)
│   └── data/
│       └── songs.json     # Sample song records
├── Dockerfile             # Container build configuration
├── requirements.txt       # Python dependencies
└── README.md              # Project documentation
```

## API Endpoints

| Method | Endpoint | Description | Success Status |
| :--- | :--- | :--- | :--- |
| `GET` | `/health` | Verify the Songs service is running and healthy | `200 OK` |
| `GET` | `/song` | Retrieve song records | `200 OK` |
| `GET` | `/song/<id>` | Retrieve a single song by ID | `200 OK` |
| `POST` | `/song` | Add a new song record | `201 Created` |
| `PUT` | `/song/<id>` | Update an existing song record | `200 OK` |
| `DELETE` | `/song/<id>` | Delete a song record by ID | `200 OK` / `204 No Content` |

## Local Setup & Running the Service

1. **Clone the repository:**

   ```bash
   git clone https://github.com/<your-github-username>/Back-End-Development-Songs.git
   cd Back-End-Development-Songs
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

4. **Start the Flask server:**

   ```bash
   flask run --reload --debugger
   ```

## Example `curl` Commands

* **Health check:**

  ```bash
  curl -i http://localhost:5000/health
  ```

* **Get songs:**

  ```bash
  curl -i http://localhost:5000/song
  ```

* **Update a song (`PUT`):**

  ```bash
  curl -i -X PUT http://localhost:5000/song/<id> \
    -H "Content-Type: application/json" \
    -d '{"title": "Updated Song Title", "artist": "Band Name", "lyrics": "Updated lyrics"}'
  ```

* **Delete a song (`DELETE`):**

  ```bash
  curl -i -X DELETE http://localhost:5000/song/<id>
  ```

## OpenShift Deployment Overview

1. **Deploy MongoDB image & create Songs app:**

   ```bash
   oc new-app <songs-image-or-repo> --name=songs
   oc expose svc/songs
   ```

2. **Verify the deployed health endpoint:**

   ```bash
   curl -i https://<songs-route-url>/health
   ```