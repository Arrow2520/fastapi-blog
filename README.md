# 🚀 FastAPI Blog Platform

A production-ready backend for a modern blogging platform built with **FastAPI**. The project demonstrates secure authentication, RESTful API design, cloud-based image storage, database migrations, automated testing, and containerized deployment.

---

## ✨ Features

* 🔐 JWT-based Authentication & Authorization
* 👤 User Registration & Login
* 🔑 Secure Password Reset via Email
* 📝 CRUD Operations for Blog Posts
* 🖼️ Profile Image Uploads
* ☁️ AWS S3 Integration for Image Storage
* 🗄️ PostgreSQL Database
* 🧩 SQLAlchemy ORM
* 🔄 Alembic Database Migrations
* ✅ Automated Testing using Pytest
* 📦 Dockerized Deployment
* 📚 Interactive API Documentation (Swagger UI)

---

## 🛠️ Tech Stack

| Category          | Technologies |
| ----------------- | ------------ |
| Language          | Python       |
| Backend Framework | FastAPI      |
| Database          | PostgreSQL   |
| ORM               | SQLAlchemy   |
| Authentication    | JWT (OAuth2) |
| Migrations        | Alembic      |
| Cloud Storage     | AWS S3       |
| Testing           | Pytest       |
| Containerization  | Docker       |
| Validation        | Pydantic     |

---

## 🏗️ Architecture

```text
                        Client
                           │
                     HTTP Requests
                           │
                    FastAPI Application
                           │
        ┌──────────────┬───────────────┐
        │              │               │
 Authentication     API Routers     Business Logic
        │              │               │
        └──────────────┴───────────────┘
                           │
                     SQLAlchemy ORM
                           │
                     PostgreSQL Database

             Profile Images → AWS S3 Bucket
```

---

## 📂 Project Structure

```text
.
├── alembic/              # Database migrations
├── media/                # Uploaded media (local)
├── populate_images/      # Image population scripts
├── routers/              # API endpoints
│   ├── posts.py
│   └── users.py
├── static/
├── templates/
├── tests/                # Automated tests
├── auth.py               # Authentication logic
├── config.py             # Environment configuration
├── database.py           # Database connection
├── email_utils.py        # Password reset email utilities
├── image_utils.py        # Image upload & AWS S3 logic
├── models.py             # SQLAlchemy models
├── schemas.py            # Pydantic schemas
├── populate_db.py        # Database seeding
├── main.py               # FastAPI entry point
└── requirements.txt
```

---

## 🚀 Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/<your-username>/<repository-name>.git
cd <repository-name>
```

---

### 2. Create a Virtual Environment

```bash
python -m venv .venv
```

Activate it:

Windows

```bash
.venv\Scripts\activate
```

Linux / macOS

```bash
source .venv/bin/activate
```

---

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

---

### 4. Configure Environment Variables

Create a `.env` file in the project root.

```env
DATABASE_HOST=
DATABASE_PORT=
DATABASE_NAME=
DATABASE_USERNAME=
DATABASE_PASSWORD=

SECRET_KEY=
ALGORITHM=
ACCESS_TOKEN_EXPIRE_MINUTES=

EMAIL_HOST=
EMAIL_PORT=
EMAIL_USERNAME=
EMAIL_PASSWORD=

AWS_ACCESS_KEY_ID=
AWS_SECRET_ACCESS_KEY=
AWS_BUCKET_NAME=
AWS_REGION=
```

---

### 5. Apply Database Migrations

```bash
alembic upgrade head
```

---

### 6. Run the Application

```bash
uvicorn main:app --reload
```

---

## 🐳 Docker

Build and start the application:

```bash
docker compose up --build
```

---

## 🧪 Running Tests

Execute the test suite using:

```bash
pytest
```

or

```bash
pytest -v
```

---

## 📖 API Documentation

Once the server is running:

Swagger UI

```
http://localhost:8000/docs
```

ReDoc

```
http://localhost:8000/redoc
```

---

## 📸 Screenshots

Add screenshots here after deployment.

* Swagger UI
* Login Page
* Blog Dashboard
* Docker Container Running
* AWS S3 Image Upload
* Password Reset Email

---

## 🎯 What I Learned

Through this project I gained hands-on experience with:

* Building scalable REST APIs using FastAPI
* JWT Authentication & Authorization
* Database design with SQLAlchemy & PostgreSQL
* Database versioning using Alembic
* Secure password reset via email
* Cloud storage integration with AWS S3
* Image upload handling
* Writing automated backend tests using Pytest
* Containerizing applications with Docker
* Preparing backend services for production deployment

---

## 🚀 Future Improvements

* Search functionality
* Pagination & Filtering
* Categories & Tags
* Comments System
* Like & Bookmark Features
* CI/CD using GitHub Actions
* Redis Caching
* Rate Limiting
* WebSocket Notifications

---

## 👨‍💻 Author

**Soubhik Raha**

If you found this project interesting, feel free to ⭐ the repository!
