# Final Examination Task (Evaluation 2): Containerized Django To-Do Application

**Course:** Backend Development Laboratory (CSFS3008P)  
**Author:** Ansh Tyagi  
**SAP ID:** 590014867  

---

## 1. Application Description
A database-driven **To-Do Management Web Application** built using Python's **Django** framework (MVT architecture) and containerized with **Docker**.  
Based on **Experiment 15**, this version supports full **CRUD** operations and **persistent SQLite storage** via a Docker bind-mounted volume (`./docker-data` -> `/app/data`):

- **Create Tasks** (`POST /add/`): Add new tasks with instant saving to SQLite.
- **View Tasks** (`GET /`): Dashboard showing all tasks with Total, Completed, and Pending counters.
- **Update & Complete Tasks** (`GET|POST /edit/<id>/` & `/toggle/<id>/`): Edit task titles, toggle completion checkboxes, and mark tasks Pending/Done.
- **Delete Tasks** (`GET /delete/<id>/`): Remove tasks permanently from the database.

---

## 2. Technologies Used
- **Backend Framework:** Python 3.12 + Django 5.2
- **Database:** SQLite (`db.sqlite3` stored inside `/app/data`)
- **Containerization:** Docker (`python:3.12-slim`)
- **Frontend:** Django Templates (HTML5 + CSS3)

---

## 3. Directory Structure
```text
evaluation2/
├── Dockerfile                 # Multi-step container build & 0.0.0.0:8000 startup
├── .dockerignore              # Excludes cache, git, and local db artifacts
├── requirements.txt           # Python dependencies (Django)
├── manage.py                  # Django CLI entrypoint
├── README.md                  # Full documentation & source code
├── docker-data/               # Local persistent directory mounted to /app/data
│   └── db.sqlite3             # Persistent SQLite database (auto-generated at runtime)
├── screenshots/               # Submission evidence screenshots for Viva/Evaluation
├── todo_project/
│   ├── settings.py            # Configures DATA_DIR=/app/data & ALLOWED_HOSTS=['*']
│   └── urls.py                # Root URL routing
└── todo/
    ├── admin.py               # Admin site registration
    ├── models.py              # Task model
    ├── urls.py                # CRUD route definitions
    ├── views.py               # CRUD controllers (list, add, edit, toggle, delete)
    ├── static/todo/style.css  # UI styling
    └── templates/todo/        # base.html, navbar.html, task_list.html, add_task.html, edit_task.html
```

---

## 4. Local Setup Instructions (Without Docker)
```bash
cd evaluation2
py -m pip install -r requirements.txt
py manage.py migrate
py manage.py runserver
```
Open **`http://127.0.0.1:8000/`** in your browser. Locally, `settings.py` defaults `DATA_DIR` to `./docker-data`.

---

## 5. Docker Image Build Command
From inside `evaluation2/`:
```bash
docker build -t todo-app:v1 .
```
Verify the built image:
```bash
docker images todo-app:v1
```

---

## 6. Docker Run Command (With Port Mapping & Volume)

### Windows PowerShell
```powershell
docker run -d `
  --name todo-app `
  -p 8080:8000 `
  -v "${PWD}/docker-data:/app/data" `
  todo-app:v1
```

### Linux / macOS / Git Bash
```bash
docker run -d \
  --name todo-app \
  -p 8080:8000 \
  -v "$(pwd)/docker-data:/app/data" \
  todo-app:v1
```

---

## 7. Application URL
Once the container is running, open the application in your browser at:
```text
http://localhost:8080
```

---

## 8. Volume Mapping Explanation
- Inside the container, `ENV DATA_DIR=/app/data` directs Django's `DATABASES['default']['NAME']` in `todo_project/settings.py` to `/app/data/db.sqlite3`.
- The flag `-v "${PWD}/docker-data:/app/data"` bind-mounts your local `evaluation2/docker-data/` folder directly to `/app/data` inside the container.
- Container startup automatically runs `python manage.py migrate --noinput` before binding `0.0.0.0:8000`. On first boot, Django creates `db.sqlite3` inside your local `docker-data/` folder; on subsequent runs or container recreations, all existing tasks are preserved intact.

---

## 9. Data Persistence Test Instructions
1. Ensure the container is running on `http://localhost:8080` and create/update a task in the browser.
2. Verify that `db.sqlite3` exists in `evaluation2/docker-data/` on your host machine.
3. Stop and permanently delete the running container:
   ```bash
   docker stop todo-app
   docker rm todo-app
   ```
4. Recreate the container using the exact same volume mapping:
   ```powershell
   docker run -d --name todo-app -p 8080:8000 -v "${PWD}/docker-data:/app/data" todo-app:v1
   ```
5. Refresh **`http://localhost:8080`** — all previously created and updated tasks remain available.

---

## 10. Useful Docker Commands
```bash
# 1. Build image
docker build -t todo-app:v1 .

# 2. Run detached container with port & volume mapping
docker run -d --name todo-app -p 8080:8000 -v "${PWD}/docker-data:/app/data" todo-app:v1

# 3. List running containers
docker ps

# 4. Inspect container logs & HTTP traffic
docker logs todo-app

# 5. Execute commands inside running container (inspect persisted data)
docker exec todo-app ls -la /app/data

# 6. Stop running container
docker stop todo-app

# 7. Remove stopped container
docker rm todo-app
```

---

## 11. Submission Evidence & Screenshots
| # | Required Evidence | Screenshot |
| :--- | :--- | :--- |
| **1** | Successful Docker image build (`docker build -t todo-app:v1 .`) | [`01-docker-build.png`](screenshots/01-docker-build.png) |
| **2** | Running container verification (`docker run` & `docker ps`) | [`02-docker-run-and-ps.png`](screenshots/02-docker-run-and-ps.png) |
| **3** | Container startup logs & Django migrations (`docker logs todo-app`) | [`03-docker-logs-migrations.png`](screenshots/03-docker-logs-migrations.png) |
| **4 & 5** | Data stored in `docker-data/` (`docker exec` + `ls docker-data`) & container stopped/removed (`docker stop`, `docker rm`, `docker ps -a`) | [`04-docker-data-and-stop-rm.png`](screenshots/04-docker-data-and-stop-rm.png) |
| **6** | New container recreated with same volume (`docker run` + `docker ps`) | [`05-container-recreated.png`](screenshots/05-container-recreated.png) |
| **3 & 7** | Application running at `http://localhost:8080` & data preserved (`"Backend endsem"`) after container recreation | [`06-app-browser-persisted-data.png`](screenshots/06-app-browser-persisted-data.png) |
| **Cleanup** | Final container stop and removal (`docker stop` & `docker rm`) | [`07-final-cleanup.png`](screenshots/07-final-cleanup.png) |

### 1. Successful Docker Image Build
![Docker Build](screenshots/01-docker-build.png)

### 2. Running Container (`docker run` & `docker ps`)
![Docker Run and PS](screenshots/02-docker-run-and-ps.png)

### 3. Container Logs & Database Migrations (`docker logs todo-app`)
![Docker Logs](screenshots/03-docker-logs-migrations.png)

### 4 & 5. Data Stored in `docker-data/` + Container Stopped & Removed
![Docker Data and Stop/RM](screenshots/04-docker-data-and-stop-rm.png)

### 6. New Container Recreated with Same Volume Mount
![Container Recreated](screenshots/05-container-recreated.png)

### 7. Application Running in Browser (`http://localhost:8080`) with Persisted Data After Recreation
![App Running with Persisted Data](screenshots/06-app-browser-persisted-data.png)

### 8. Final Cleanup (`docker stop` & `docker rm`)
![Final Cleanup](screenshots/07-final-cleanup.png)

---

## 💻 Source Code

### `Dockerfile`
```dockerfile
# Use official lightweight Python base image
FROM python:3.12-slim

# Prevent Python from buffering stdout/stderr and writing .pyc files
ENV PYTHONDONTWRITEBYTECODE=1
ENV PYTHONUNBUFFERED=1
ENV DATA_DIR=/app/data

# Set working directory inside container
WORKDIR /app

# Copy dependency file and install packages
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# Copy application source code
COPY . .

# Ensure persistent data directory exists
RUN mkdir -p /app/data

# Document container listening port
EXPOSE 8000

# Apply database migrations on mounted volume and run server on 0.0.0.0:8000
CMD ["sh", "-c", "python manage.py migrate --noinput && python manage.py runserver 0.0.0.0:8000"]
```

### `.dockerignore`
```text
__pycache__/
*.pyc
*.pyo
*.pyd
*.sqlite3
docker-data/
.git/
.gitignore
.env
.vscode/
README.md
```

### `requirements.txt`
```text
Django>=5.0,<6.0
```

### `todo_project/settings.py` (Key Configuration)
```python
import os
from pathlib import Path

BASE_DIR = Path(__file__).resolve().parent.parent

ALLOWED_HOSTS = ['*']

CSRF_TRUSTED_ORIGINS = [
    'http://localhost:8080',
    'http://127.0.0.1:8080',
    'http://localhost:8000',
    'http://127.0.0.1:8000',
]

DATA_DIR = Path(os.environ.get('DATA_DIR', BASE_DIR / 'docker-data'))
DATA_DIR.mkdir(parents=True, exist_ok=True)

DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.sqlite3',
        'NAME': DATA_DIR / 'db.sqlite3',
    }
}
```

### `todo_project/urls.py`
```python
from django.contrib import admin
from django.urls import path, include

urlpatterns = [
    path('admin/', admin.site.urls),
    path('', include('todo.urls')),
]
```

### `todo/models.py`
```python
from django.db import models

class Task(models.Model):
    title = models.CharField(max_length=200)
    completed = models.BooleanField(default=False)
    created_at = models.DateTimeField(auto_now_add=True)

    def __str__(self):
        return self.title
```

### `todo/urls.py`
```python
from django.urls import path
from . import views

urlpatterns = [
    path('', views.task_list, name='task_list'),
    path('add/', views.add_task, name='add_task'),
    path('edit/<int:task_id>/', views.edit_task, name='edit_task'),
    path('toggle/<int:task_id>/', views.toggle_task, name='toggle_task'),
    path('delete/<int:task_id>/', views.delete_task, name='delete_task'),
]
```

### `todo/views.py`
```python
from django.shortcuts import render, redirect, get_object_or_404
from .models import Task

def task_list(request):
    tasks = Task.objects.all().order_by('-created_at')
    total_count = tasks.count()
    completed_count = tasks.filter(completed=True).count()
    pending_count = total_count - completed_count
    return render(request, 'todo/task_list.html', {
        'tasks': tasks,
        'total_count': total_count,
        'completed_count': completed_count,
        'pending_count': pending_count
    })

def add_task(request):
    if request.method == 'POST':
        title = request.POST.get('title', '').strip()
        if title:
            Task.objects.create(title=title)
        return redirect('task_list')
    return render(request, 'todo/add_task.html')

def edit_task(request, task_id):
    task = get_object_or_404(Task, id=task_id)
    if request.method == 'POST':
        title = request.POST.get('title', '').strip()
        if title:
            task.title = title
            task.completed = request.POST.get('completed') == 'on'
            task.save()
        return redirect('task_list')
    return render(request, 'todo/edit_task.html', {'task': task})

def toggle_task(request, task_id):
    task = get_object_or_404(Task, id=task_id)
    task.completed = not task.completed
    task.save()
    return redirect('task_list')

def delete_task(request, task_id):
    task = get_object_or_404(Task, id=task_id)
    task.delete()
    return redirect('task_list')
```

### `todo/admin.py`
```python
from django.contrib import admin
from .models import Task

@admin.register(Task)
class TaskAdmin(admin.ModelAdmin):
    list_display = ('title', 'completed', 'created_at')
    list_filter = ('completed', 'created_at')
    search_fields = ('title',)
```

### `todo/templates/todo/task_list.html`
```html
{% extends 'todo/base.html' %}

{% block title %}My To-Do List | Django Todo{% endblock %}

{% block content %}
<div class="card">
    <div class="card-header">
        <div>
            <h2>My Tasks</h2>
            <p class="subtitle">Organize and manage your day-to-day workflow.</p>
        </div>
        <a href="{% url 'add_task' %}" class="btn-primary">+ Create New Task</a>
    </div>

    <div class="stats-bar">
        <div class="stat-pill">Total: <strong>{{ total_count }}</strong></div>
        <div class="stat-pill success">Completed: <strong>{{ completed_count }}</strong></div>
        <div class="stat-pill pending">Pending: <strong>{{ pending_count }}</strong></div>
    </div>

    <ul class="task-list">
        {% for task in tasks %}
        <li class="task-item {% if task.completed %}is-completed{% endif %}">
            <div class="task-info">
                <a href="{% url 'toggle_task' task.id %}" class="check-box" title="Toggle status">
                    {% if task.completed %}✓{% endif %}
                </a>
                <div class="task-text">
                    <span class="task-title">{{ task.title }}</span>
                    <span class="task-meta">Created {{ task.created_at|date:"M d, Y H:i" }}</span>
                </div>
            </div>
            <div class="task-actions">
                <a href="{% url 'toggle_task' task.id %}" class="btn-action toggle">
                    {% if task.completed %}Mark Pending{% else %}Mark Done{% endif %}
                </a>
                <a href="{% url 'edit_task' task.id %}" class="btn-action edit">Edit</a>
                <a href="{% url 'delete_task' task.id %}" class="btn-action delete" onclick="return confirm('Delete this task?');">Delete</a>
            </div>
        </li>
        {% empty %}
        <li class="empty-state">
            <p>🎉 No tasks in your list yet! Click below to create your first task.</p>
            <a href="{% url 'add_task' %}" class="btn-primary">Add a Task Now</a>
        </li>
        {% endfor %}
    </ul>
</div>
{% endblock %}
```

### `todo/templates/todo/edit_task.html`
```html
{% extends 'todo/base.html' %}

{% block title %}Edit Task | Django Todo{% endblock %}

{% block content %}
<div class="card form-card">
    <h2>Edit Task</h2>
    <p class="subtitle">Update the title or completion status of your task below.</p>

    <form method="post" action="{% url 'edit_task' task.id %}">
        {% csrf_token %}
        <div class="form-group">
            <label for="title">Task Title</label>
            <input type="text" id="title" name="title" value="{{ task.title }}" required autofocus>
        </div>

        <div class="form-group" style="flex-direction: row; align-items: center; gap: 10px;">
            <input type="checkbox" id="completed" name="completed" {% if task.completed %}checked{% endif %}>
            <label for="completed" style="margin: 0;">Mark as Completed</label>
        </div>

        <div class="form-actions">
            <button type="submit" class="btn-primary">Update Task</button>
            <a href="{% url 'task_list' %}" class="btn-secondary">Cancel</a>
        </div>
    </form>
</div>
{% endblock %}
```
