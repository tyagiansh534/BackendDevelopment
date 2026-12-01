# Docker Build & Docker Compose Hands-on

**Course:** Backend Development (CSFS3008) — Theory Unit 4 L37–L39  
**Author:** Ansh Tyagi  
**SAP ID:** 590014867  

---

## 1. Overview
This module demonstrates building custom Docker images and orchestrating multi-container services:
- `Dockerfile`: Multi-layer build definition customizing an Alpine Nginx web server.
- `index.html`: Custom static web page injected at image build time.
- `compose.yaml`: Declarative service definition mapping port `8080:80`.

---

## 2. Build and Run Commands

### Method A: Build & Run via Docker CLI
```bash
# 1. Build the image
docker build -t custom-nginx-backend:latest .

# 2. Run container
docker run -d -p 8080:80 --name backend_web custom-nginx-backend:latest
```

### Method B: Run via Docker Compose (Recommended)
```bash
# Start service in background
docker compose up -d --build

# View container logs
docker compose logs

# Stop service
docker compose down
```

Open `http://localhost:8080` in your web browser.

---

## 💻 Source Code

### `Dockerfile`
```dockerfile
# Use lightweight official Nginx Alpine image
FROM nginx:alpine

# Copy custom static landing page into Nginx document root
COPY index.html /usr/share/nginx/html/index.html

# Expose standard HTTP port
EXPOSE 80

# Run Nginx in foreground
CMD ["nginx", "-g", "daemon off;"]
```

### `compose.yaml`
```yaml
services:
  web:
    build: .
    image: custom-nginx-backend:latest
    container_name: backend_nginx_container
    ports:
      - "8080:80"
    restart: always
```

### `index.html`
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Docker Custom Build | Nginx</title>
    <style>
        body { font-family: system-ui, sans-serif; background: #0f172a; color: #f8fafc; display: flex; justify-content: center; align-items: center; min-height: 100vh; margin: 0; }
        .card { background: #1e293b; padding: 40px; border-radius: 12px; border: 1px solid #334155; text-align: center; max-width: 500px; }
        h1 { color: #38bdf8; margin-top: 0; }
        p { color: #94a3b8; }
        .badge { background: #0284c7; color: white; padding: 6px 12px; border-radius: 20px; font-size: 13px; font-weight: bold; }
    </style>
</head>
<body>
    <div class="card">
        <h1>🐳 Dockerized Nginx Server</h1>
        <p>Built using custom <code>Dockerfile</code> and orchestrated with <code>compose.yaml</code>.</p>
        <p><strong>Author:</strong> Ansh Tyagi (SAP ID: 590014867)</p>
        <span class="badge">Container Status: Running (Port 8080)</span>
    </div>
</body>
</html>
```
