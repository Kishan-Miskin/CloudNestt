<div align="center">

```
 ██████╗██╗      ██████╗ ██╗   ██╗██████╗ ███╗   ██╗███████╗███████╗████████╗
██╔════╝██║     ██╔═══██╗██║   ██║██╔══██╗████╗  ██║██╔════╝██╔════╝╚══██╔══╝
██║     ██║     ██║   ██║██║   ██║██║  ██║██╔██╗ ██║█████╗  ███████╗   ██║   
██║     ██║     ██║   ██║██║   ██║██║  ██║██║╚██╗██║██╔══╝  ╚════██║   ██║   
╚██████╗███████╗╚██████╔╝╚██████╔╝██████╔╝██║ ╚████║███████╗███████║   ██║   
 ╚═════╝╚══════╝ ╚═════╝  ╚═════╝ ╚═════╝ ╚═╝  ╚═══╝╚══════╝╚══════╝   ╚═╝  
```

**A containerised file storage web app — upload, browse, and download files from your browser.**

[![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?style=flat-square&logo=docker&logoColor=white)](https://docs.docker.com/compose/)
[![Python](https://img.shields.io/badge/Python-3.10-3776AB?style=flat-square&logo=python&logoColor=white)](https://python.org)
[![Flask](https://img.shields.io/badge/Flask-REST_API-000000?style=flat-square&logo=flask&logoColor=white)](https://flask.palletsprojects.com/)
[![nginx](https://img.shields.io/badge/nginx-Reverse_Proxy-009639?style=flat-square&logo=nginx&logoColor=white)](https://nginx.org)
[![Gunicorn](https://img.shields.io/badge/Gunicorn-WSGI_Server-499848?style=flat-square&logo=gunicorn&logoColor=white)](https://gunicorn.org)
[![License](https://img.shields.io/badge/License-MIT-7c6dff?style=flat-square)](LICENSE)

<br/>

![CloudNest Preview](https://via.placeholder.com/800x400/0a0a0f/7c6dff?text=CloudNest+%E2%80%94+File+Storage+UI)

</div>

---

## ☁ What is CloudNest?

**CloudNest** is a self-hosted, containerised file storage application. Drop any file into the browser, and it lands on your server — instantly viewable as a gallery, downloadable on demand. No cloud accounts. No third-party services. Just your machine and a single `docker-compose up`.

```
Browser  ──►  nginx :8080  ──►  GET /          → index.html  (static)
                             ──►  POST /upload   → Flask API
                             ──►  GET  /files    → Flask API
                             ──►  GET  /download → Flask API
                                        │
                                   ./uploads/  (host volume)
```

---

## ✦ Features

| | Feature |
|---|---|
| 📁 | **Drag & drop upload** — drag files directly onto the browser |
| 🖼️ | **Image gallery** — uploaded images render as a live photo grid |
| 🔍 | **Lightbox viewer** — click any image to fullscreen zoom |
| ⬇️ | **One-click download** — every file has a direct download link |
| 📄 | **Non-image support** — PDFs, videos, ZIPs shown with smart file icons |
| 🔄 | **Auto-refresh** — gallery updates automatically after each upload |
| 🐳 | **Fully containerised** — one command starts everything |
| 💾 | **Persistent storage** — files survive container restarts via host volume |

---

## 🗂 Project Structure

```
cloudnest/
├── 📄 docker-compose.yml       ← Orchestrates all services
│
├── 🌐 frontend/
│   └── index.html              ← Upload UI + image gallery (vanilla HTML/JS)
│
├── 🐍 backend/
│   ├── app.py                  ← Flask REST API (upload / list / download)
│   └── Dockerfile              ← Python 3.10 + Gunicorn image
│
├── ⚙️  nginx/
│   └── nginx.conf              ← Reverse proxy + static file server
│
└── 📦 uploads/                 ← Persisted uploaded files (bind mount)
```

---

## 🏗 Architecture

```
┌─────────────────────────────────────────────────────┐
│               docker-compose network                 │
│                                                      │
│   ┌──────────────────────────────────────────────┐  │
│   │               nginx  (port 80)               │  │
│   │                                              │  │
│   │  GET /          GET /upload,/files,/download │  │
│   └──────┬──────────────────────┬───────────────┘  │
│          │                      │                   │
│   ┌──────▼──────┐      ┌────────▼──────────────┐   │
│   │  frontend/  │      │  Flask + Gunicorn      │   │
│   │  index.html │      │  app.py  · port 5000   │   │
│   │  (static)   │      └────────────┬───────────┘   │
│   └─────────────┘                   │               │
│                              ┌──────▼──────┐        │
│                              │  uploads/   │        │
│                              │ (host vol.) │        │
│                              └─────────────┘        │
└─────────────────────────────────────────────────────┘
         ▲
    Browser @ localhost:8080
```

---

## 🚀 Getting Started

### Prerequisites

- [Docker Engine 24+](https://docs.docker.com/engine/install/)
- [Docker Compose v2+](https://docs.docker.com/compose/install/)

> **Fedora / RHEL / CentOS users:** SELinux is active on your system. All volume mounts use `:Z` to relabel the bind mount — this is already configured. Don't remove it or you'll get 403/500 errors.

### Run in 3 steps

```bash
# 1. Clone the repo
git clone https://github.com/YOUR_USERNAME/cloudnest.git
cd cloudnest

# 2. Create the uploads directory
mkdir -p uploads

# 3. Build and start
docker-compose up --build
```

Open **[http://localhost:8080](http://localhost:8080)** in your browser. That's it.

---

## 🔌 API Reference

All routes are served by Flask on internal port `5000`, proxied through nginx.

| Method | Route | Description | Response |
|--------|-------|-------------|----------|
| `POST` | `/upload` | Upload a file (`multipart/form-data`, field: `file`) | `200 OK` / `400` |
| `GET` | `/files` | List all uploaded filenames | `200 JSON array` |
| `GET` | `/download/<filename>` | Download a specific file | `200 file` / `404` |

**Example — list files:**
```bash
curl http://localhost:8080/files
# ["photo.jpg", "report.pdf", "notes.txt"]
```

**Example — upload a file:**
```bash
curl -X POST -F "file=@photo.jpg" http://localhost:8080/upload
# File uploaded successfully
```

---

## ⚙️ Configuration

### Volume mounts

| Host path | Container path | Service | Purpose |
|-----------|---------------|---------|---------|
| `./uploads` | `/app/uploads` | backend | Persistent file storage |
| `./frontend` | `/usr/share/nginx/html` | nginx | Static HTML/JS |
| `./nginx/nginx.conf` | `/etc/nginx/conf.d/default.conf` | nginx | Proxy config |

### Environment

No environment variables are required for basic usage. To customise the upload folder inside the container, edit `UPLOAD_FOLDER` in `backend/app.py`.

---

## 🐳 Docker Commands

```bash
# Start in background
docker-compose up -d --build

# View all logs
docker-compose logs -f

# View backend logs only
docker-compose logs -f backend

# Stop everything
docker-compose down

# Rebuild only the backend after code changes
docker-compose up -d --build backend

# Remove containers + volumes (⚠️ deletes uploads)
docker-compose down -v
```

---

## 🛠 Tech Stack

| Layer | Technology |
|-------|-----------|
| Language | Python 3.10 |
| Web framework | Flask |
| WSGI server | Gunicorn |
| Reverse proxy | nginx 1.29 |
| Containerisation | Docker + Docker Compose |
| Frontend | Vanilla HTML / CSS / JavaScript |

---

## 📁 app.py — Route Summary

```python
@app.route("/upload", methods=["POST"])   # Save uploaded file to /app/uploads
@app.route("/files")                      # Return JSON list of all filenames
@app.route("/download/<filename>")        # Serve file as download response
```

---

## 🔒 Known Limitations / Production Notes

> This project is built for learning and local use. Before deploying publicly:

- [ ] Sanitise filenames (`werkzeug.utils.secure_filename`)
- [ ] Add file size limits (`MAX_CONTENT_LENGTH` in Flask)
- [ ] Restrict allowed file types (extension allowlist)
- [ ] Add authentication — currently anyone with the URL can upload
- [ ] Use a named Docker volume (not a bind mount) for uploads in production
- [ ] Set up HTTPS via Let's Encrypt + nginx SSL config

---

## 📄 License

```
MIT License — free to use, modify, and distribute.
```

---

<div align="center">

Built with 🐍 Flask · 🐳 Docker · ⚙️ nginx

**[⭐ Star this repo](https://github.com/YOUR_USERNAME/cloudnest)** if it helped you learn containerisation!

</div>
