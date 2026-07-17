# 🚀 Growfinix Task 5 - Containerization & CI/CD Pipeline

## 📌 Project Overview

This project demonstrates how to containerize a full-stack application using Docker and automate the build and deployment process with GitHub Actions. The frontend and backend are containerized separately and managed together using Docker Compose.

---

## 🛠️ Tech Stack

- Next.js (Frontend)
- Node.js + Express.js (Backend)
- Docker
- Docker Compose
- GitHub Actions
- AWS / DigitalOcean (Deployment Ready)

---

## 📂 Project Structure

```
Growfinix-Task5-Containerization-CICD/
│
├── backend/
│   ├── Dockerfile
│   └── ...
│
├── frontend/
│   ├── Dockerfile
│   └── ...
│
├── .github/
│   └── workflows/
│       └── deploy.yml
│
├── docker-compose.yml
├── README.md
```

---

## ✨ Features

- Dockerized Frontend
- Dockerized Backend
- Docker Compose Configuration
- GitHub Actions CI/CD Workflow
- Automatic Docker Image Build
- Deployment Ready for AWS/DigitalOcean

---

## 🐳 Docker Setup

### Build Docker Images

```bash
docker build -t growfinix-backend ./backend
docker build -t growfinix-frontend ./frontend
```

### Run with Docker Compose

```bash
docker compose up --build
```

---

## 💻 Run Locally

### Backend

```bash
cd backend
npm install
npm run dev
```

Backend runs on:

```
http://localhost:5000
```

### Frontend

```bash
cd frontend
npm install
npm run dev
```

Frontend runs on:

```
http://localhost:3000
```

---

## ⚙️ GitHub Actions CI/CD

The workflow automatically performs the following tasks whenever code is pushed to the **main** branch:

- Checkout Repository
- Setup Node.js Environment
- Install Dependencies
- Build Docker Images
- Run Docker Containers
- Ready for Deployment to AWS/DigitalOcean

---

## ☁️ Deployment

The project is configured for containerized deployment using Docker and GitHub Actions. The workflow can be extended to deploy Docker containers to AWS or DigitalOcean by configuring deployment credentials and GitHub Secrets.

---

## 📸 Project Output

### Frontend

- Professional Dashboard
- Docker Status
- CI/CD Status
- Deployment Ready
- Project Status

### Backend

```json
{
  "message": "Backend Running Successfully 🚀"
}
```

---

## 👨‍💻 Author

**Amrita Shrivastava**

---

## 📄 License

This project was developed as part of the **Growfinix Internship Task 5 – Containerization & CI/CD Pipeline**.
