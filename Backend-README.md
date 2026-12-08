# Back-end-Development-Capstone

A full-stack Django band management web application that integrates with independent Flask microservices for Songs and Pictures, backed by relational database migrations, Django Admin, Docker containerization, and Kubernetes deployment.

## Features

* **Band Web Portal:** Interactive pages for Home, Songs (including lyrics modal dialogs), Photos, and Concerts.
* **Microservice Integration:** Connects seamlessly with the `Back-End-Development-Pictures` and `Back-End-Development-Songs` REST APIs.
* **Database & Admin Management:** Built-in Django ORM models, schema migrations, and a full-featured Django Admin interface (`/admin`).
* **Containerized & Cloud-Ready:** Includes a `Dockerfile` and Kubernetes deployment manifests (`kubectl apply`) for production-ready deployment.

## Project Structure

```
Back-end-Development-Capstone/
├── concert/               # Main Django project configuration (settings, urls, wsgi)
├── songs/                 # Songs app (models, views, migrations, templates)
├── photos/                # Photos app (models, views, migrations, templates)
├── concerts/              # Concerts app (models, views, migrations, templates)
├── templates/             # Shared HTML templates and modals
├── static/                # Static assets (CSS, JS, images)
├── deployment.yml         # Kubernetes deployment and service manifests
├── Dockerfile             # Container build instructions
├── manage.py              # Django management CLI
├── requirements.txt       # Python dependencies
└── README.md              # Project documentation
```

## Local Setup & Database Migrations

1. **Clone the repository:**
   ```bash
   git clone https://github.com/<your-github-username>/Back-end-Development-Capstone.git
   cd Back-end-Development-Capstone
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

4. **Apply database migrations:**
   ```bash
   python3 manage.py makemigrations
   python3 manage.py migrate
   ```

5. **Create an admin superuser:**
   ```bash
   python3 manage.py createsuperuser
   ```

6. **Run the development server:**
   ```bash
   python3 manage.py runserver
   ```

## Application Routes

| Route | Description |
| :--- | :--- |
| `/` | Band Home page with overview and navigation |
| `/songs` | Song catalog with interactive lyrics modal dialogs |
| `/photos` | Band photo gallery integrated with the Pictures service |
| `/concerts` | Upcoming and past concert schedule and details |
| `/admin` | Django Admin portal for managing models and records |

## Docker & Kubernetes Deployment

1. **Build the Docker image:**
   ```bash
   docker build -t django-capstone:latest .
   ```

2. **Deploy to Kubernetes:**
   ```bash
   kubectl apply -f deployment.yml
   kubectl get pods
   kubectl get services
   ```