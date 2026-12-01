# Experiment 15: Django To-Do Application (v1 Basic)

**Course:** Backend Development Laboratory (CSFS3008P)  
**Author:** Ansh Tyagi  
**SAP ID:** 590014867  

---

## 1. Objective
To install, set up, and develop a full-featured, database-driven **To-Do Application** using the **Django** web framework (MVT architecture) and an **SQLite** database.

---

## 2. Architecture & Concepts Implemented

- **Model-View-Template (MVT):**
  - **Model (`todo/models.py`):** `Task` model with `title` (CharField), `completed` (BooleanField), and `created_at` (DateTimeField).
  - **Views (`todo/views.py`):** Functions handling task listing (`task_list`), creation (`add_task`), status toggling (`toggle_task`), and deletion (`delete_task`).
  - **Templates (`todo/templates/todo/`):** Modular templates showcasing template inheritance (`extends 'todo/base.html'`) and partial inclusions (`include 'todo/navbar.html'`).
  - **Static Files (`todo/static/todo/`):** Custom CSS loaded via `load static`.
- **Django ORM & Migrations:** Schema generated using `makemigrations` and applied with `migrate`.
- **Admin Interface (`todo/admin.py`):** Model registered with custom filters and search capabilities.

---

## 3. Directory Structure

```
Experiment 15 - Django Todo App v1 Basic/
├── manage.py                        # Django administrative CLI
├── db.sqlite3                       # SQLite database
├── README.md                        # Documentation
│
├── todo_project/                    # Project root package
│   ├── __init__.py
│   ├── settings.py                  # Project settings (INSTALLED_APPS, static, database)
│   ├── urls.py                      # Root URL router
│   ├── asgi.py
│   └── wsgi.py
│
└── todo/                            # Django Application
    ├── __init__.py
    ├── admin.py                     # Django Admin registration
    ├── apps.py
    ├── models.py                    # Task database model
    ├── views.py                     # CRUD business logic
    ├── urls.py                      # App-level routing
    ├── migrations/                  # Database migration files
    │   ├── __init__.py
    │   └── 0001_initial.py
    ├── templates/todo/              # HTML Templates
    │   ├── base.html                # Base layout
    │   ├── navbar.html              # Modular navbar component
    │   ├── task_list.html           # Task listing & actions
    │   └── add_task.html            # Task creation form
    └── static/todo/                 # Static Assets
        └── style.css                # Application styling
```

---

## 4. How to Run

### Step 1: Navigate to directory
```bash
cd "Lab/Experiment 15 - Django Todo App v1 Basic"
```

### Step 2: Run Database Migrations (if needed)
```bash
py manage.py makemigrations
py manage.py migrate
```

### Step 3: Start the Development Server
```bash
py manage.py runserver
```

### Step 4: Open in Browser
Visit `http://127.0.0.1:8000/` to use the To-Do application.
Visit `http://127.0.0.1:8000/admin/` to access the Django administration dashboard.

---

## 💻 Source Code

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

### `todo/static/todo/style.css`
```css
:root {
    --primary: #2563eb;
    --primary-dark: #1d4ed8;
    --bg: #f8fafc;
    --card: #ffffff;
    --text: #0f172a;
    --text-muted: #64748b;
    --border: #e2e8f0;
    --success: #16a34a;
    --danger: #dc2626;
}
* { box-sizing: border-box; }
body {
    margin: 0;
    font-family: 'Segoe UI', system-ui, -apple-system, sans-serif;
    background-color: var(--bg);
    color: var(--text);
    min-height: 100vh;
    display: flex;
    flex-direction: column;
}
.navbar {
    background: #ffffff;
    border-bottom: 1px solid var(--border);
    padding: 12px 24px;
}
.nav-content {
    max-width: 800px;
    margin: 0 auto;
    display: flex;
    justify-content: space-between;
    align-items: center;
}
.brand {
    font-size: 1.25rem;
    font-weight: 700;
    color: var(--primary);
    text-decoration: none;
    display: flex;
    align-items: center;
    gap: 8px;
}
.nav-links { display: flex; align-items: center; gap: 16px; }
.nav-link { color: var(--text-muted); text-decoration: none; font-size: 14px; font-weight: 500; }
.nav-link:hover { color: var(--text); }
.nav-btn {
    background: var(--primary);
    color: white;
    padding: 6px 14px;
    border-radius: 6px;
    font-size: 13px;
    font-weight: 500;
    text-decoration: none;
}
.container {
    max-width: 800px;
    width: 100%;
    margin: 32px auto;
    padding: 0 16px;
    flex: 1;
}
.card {
    background: var(--card);
    border: 1px solid var(--border);
    border-radius: 10px;
    padding: 24px;
    box-shadow: 0 1px 3px rgba(0,0,0,0.05);
}
.form-card { max-width: 500px; margin: 0 auto; }
.card-header {
    display: flex;
    justify-content: space-between;
    align-items: center;
    flex-wrap: wrap;
    gap: 12px;
    margin-bottom: 20px;
}
h2 { margin: 0 0 4px 0; color: #0f172a; }
.subtitle { margin: 0; color: var(--text-muted); font-size: 14px; }
.stats-bar { display: flex; gap: 12px; margin-bottom: 20px; }
.stat-pill {
    background: #f1f5f9;
    padding: 4px 12px;
    border-radius: 16px;
    font-size: 13px;
    color: var(--text-muted);
}
.stat-pill.success { background: #dcfce7; color: var(--success); }
.stat-pill.pending { background: #fef3c7; color: #d97706; }
.task-list { list-style: none; padding: 0; margin: 0; }
.task-item {
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 14px;
    border-bottom: 1px solid var(--border);
    transition: background 0.2s;
}
.task-item:last-child { border-bottom: none; }
.task-item:hover { background: #f8fafc; }
.task-info { display: flex; align-items: center; gap: 12px; flex: 1; }
.check-box {
    width: 22px;
    height: 22px;
    border: 2px solid #cbd5e1;
    border-radius: 4px;
    display: flex;
    align-items: center;
    justify-content: center;
    color: var(--primary);
    text-decoration: none;
    font-weight: bold;
    font-size: 14px;
}
.task-item.is-completed .check-box {
    background: var(--primary);
    border-color: var(--primary);
    color: white;
}
.task-item.is-completed .task-title {
    text-decoration: line-through;
    color: #94a3b8;
}
.task-text { display: flex; flex-direction: column; }
.task-title { font-size: 15px; font-weight: 500; }
.task-meta { font-size: 11px; color: var(--text-muted); margin-top: 2px; }
.task-actions { display: flex; gap: 8px; }
.btn-action {
    padding: 4px 10px;
    border-radius: 4px;
    font-size: 12px;
    text-decoration: none;
    font-weight: 500;
}
.btn-action.toggle { background: #eff6ff; color: var(--primary); }
.btn-action.delete { background: #fef2f2; color: var(--danger); }
.empty-state { text-align: center; padding: 40px 16px; color: var(--text-muted); }
.empty-state p { margin-bottom: 16px; font-size: 15px; }
.btn-primary {
    background: var(--primary);
    color: white;
    padding: 8px 16px;
    border: none;
    border-radius: 6px;
    cursor: pointer;
    font-size: 14px;
    font-weight: 500;
    text-decoration: none;
    display: inline-block;
}
.btn-primary:hover { background: var(--primary-dark); }
.btn-secondary {
    background: #f1f5f9;
    color: var(--text);
    padding: 8px 16px;
    border: 1px solid var(--border);
    border-radius: 6px;
    cursor: pointer;
    font-size: 14px;
    text-decoration: none;
    display: inline-block;
}
.form-group { margin: 20px 0; display: flex; flex-direction: column; gap: 6px; }
label { font-size: 14px; font-weight: 500; }
input[type="text"] {
    padding: 10px 14px;
    border: 1px solid var(--border);
    border-radius: 6px;
    font-size: 14px;
}
.form-actions { display: flex; gap: 10px; }
.footer { text-align: center; padding: 20px; font-size: 12px; color: var(--text-muted); border-top: 1px solid var(--border); margin-top: auto; }
```

### `todo/templates/todo/add_task.html`
```html
{% extends 'todo/base.html' %}

{% block title %}Add Task | Django Todo{% endblock %}

{% block content %}
<div class="card form-card">
    <h2>Create a New Task</h2>
    <p class="subtitle">Enter the details for your new task below.</p>

    <form method="post" action="{% url 'add_task' %}">
        {% csrf_token %}
        <div class="form-group">
            <label for="title">Task Title</label>
            <input type="text" id="title" name="title" placeholder="e.g., Complete Backend Experiment 15" required autofocus>
        </div>

        <div class="form-actions">
            <button type="submit" class="btn-primary">Save Task</button>
            <a href="{% url 'task_list' %}" class="btn-secondary">Cancel</a>
        </div>
    </form>
</div>
{% endblock %}
```

### `todo/templates/todo/base.html`
```html
{% load static %}
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>{% block title %}Django To-Do Application{% endblock %}</title>
    <link rel="stylesheet" href="{% static 'todo/style.css' %}">
</head>
<body>
    {% include 'todo/navbar.html' %}

    <main class="container">
        {% block content %}{% endblock %}
    </main>

    <footer class="footer">
        <p>Experiment 15: Django To-Do App (v1 Basic) | Author: Ansh Tyagi (SAP ID: 590014867)</p>
    </footer>
</body>
</html>
```

### `todo/templates/todo/navbar.html`
```html
<header class="navbar">
    <div class="nav-content">
        <a href="{% url 'task_list' %}" class="brand">
            <span class="icon">📝</span>
            <span class="title">Django Todo v1</span>
        </a>
        <nav class="nav-links">
            <a href="{% url 'task_list' %}" class="nav-link">Task List</a>
            <a href="{% url 'add_task' %}" class="nav-btn">+ Add Task</a>
        </nav>
    </div>
</header>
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

### `todo_project/settings.py`
```python
"""
Django settings for todo_project project.

Generated by 'django-admin startproject' using Django 5.2.18.

For more information on this file, see
https://docs.djangoproject.com/en/5.2/topics/settings/

For the full list of settings and their values, see
https://docs.djangoproject.com/en/5.2/ref/settings/
"""

from pathlib import Path

# Build paths inside the project like this: BASE_DIR / 'subdir'.
BASE_DIR = Path(__file__).resolve().parent.parent


# Quick-start development settings - unsuitable for production
# See https://docs.djangoproject.com/en/5.2/howto/deployment/checklist/

# SECURITY WARNING: keep the secret key used in production secret!
SECRET_KEY = 'django-insecure-%l6udqp=4_934fptxne0^)cj_07p7-*$mb!(iu30wph@1_fuxh'

# SECURITY WARNING: don't run with debug turned on in production!
DEBUG = True

ALLOWED_HOSTS = []


# Application definition

INSTALLED_APPS = [
    'django.contrib.admin',
    'django.contrib.auth',
    'django.contrib.contenttypes',
    'django.contrib.sessions',
    'django.contrib.messages',
    'django.contrib.staticfiles',
    'todo',
]

MIDDLEWARE = [
    'django.middleware.security.SecurityMiddleware',
    'django.contrib.sessions.middleware.SessionMiddleware',
    'django.middleware.common.CommonMiddleware',
    'django.middleware.csrf.CsrfViewMiddleware',
    'django.contrib.auth.middleware.AuthenticationMiddleware',
    'django.contrib.messages.middleware.MessageMiddleware',
    'django.middleware.clickjacking.XFrameOptionsMiddleware',
]

ROOT_URLCONF = 'todo_project.urls'

TEMPLATES = [
    {
        'BACKEND': 'django.template.backends.django.DjangoTemplates',
        'DIRS': [],
        'APP_DIRS': True,
        'OPTIONS': {
            'context_processors': [
                'django.template.context_processors.request',
                'django.contrib.auth.context_processors.auth',
                'django.contrib.messages.context_processors.messages',
            ],
        },
    },
]

WSGI_APPLICATION = 'todo_project.wsgi.application'


# Database
# https://docs.djangoproject.com/en/5.2/ref/settings/#databases

DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.sqlite3',
        'NAME': BASE_DIR / 'db.sqlite3',
    }
}


# Password validation
# https://docs.djangoproject.com/en/5.2/ref/settings/#auth-password-validators

AUTH_PASSWORD_VALIDATORS = [
    {
        'NAME': 'django.contrib.auth.password_validation.UserAttributeSimilarityValidator',
    },
    {
        'NAME': 'django.contrib.auth.password_validation.MinimumLengthValidator',
    },
    {
        'NAME': 'django.contrib.auth.password_validation.CommonPasswordValidator',
    },
    {
        'NAME': 'django.contrib.auth.password_validation.NumericPasswordValidator',
    },
]


# Internationalization
# https://docs.djangoproject.com/en/5.2/topics/i18n/

LANGUAGE_CODE = 'en-us'

TIME_ZONE = 'UTC'

USE_I18N = True

USE_TZ = True


# Static files (CSS, JavaScript, Images)
# https://docs.djangoproject.com/en/5.2/howto/static-files/

STATIC_URL = 'static/'

# Default primary key field type
# https://docs.djangoproject.com/en/5.2/ref/settings/#default-auto-field

DEFAULT_AUTO_FIELD = 'django.db.models.BigAutoField'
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
