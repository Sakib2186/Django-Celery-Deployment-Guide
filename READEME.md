````md
# Celery + Redis + Supervisor Setup for Django

This guide explains how to configure:

- Celery Worker
- Celery Beat
- Redis Broker
- Supervisor Process Manager

Works for any Django project.

---

# 1. Install Required Packages

Activate your virtual environment:

```bash
source /path/to/venv/bin/activate
````

Install packages:

```bash
pip install celery redis django-celery-beat
```

Freeze requirements:

```bash
pip freeze > requirements.txt
```

---

# 2. Install Redis on Server

Install Redis:

```bash
sudo apt update
sudo apt install redis-server -y
```

Enable Redis:

```bash
sudo systemctl enable redis-server
sudo systemctl start redis-server
```

Verify:

```bash
redis-cli ping
```

Expected output:

```bash
PONG
```

---

# 3. Create celery.py in Django Project

Inside your Django project folder:

Example:

```bash
project_name/
    settings.py
    urls.py
    celery.py
```

Create:

## project_name/celery.py

```python
import os
from celery import Celery

os.environ.setdefault(
    "DJANGO_SETTINGS_MODULE",
    "project_name.settings"
)

app = Celery("project_name")

app.config_from_object(
    "django.conf:settings",
    namespace="CELERY"
)

app.autodiscover_tasks()
```

---

# 4. Update **init**.py

Inside:

## project_name/**init**.py

Add:

```python
from .celery import app as celery_app

__all__ = ("celery_app",)
```

---

# 5. Update settings.py

Add:

```python
CELERY_BROKER_URL = "redis://127.0.0.1:6379/0"

CELERY_RESULT_BACKEND = "redis://127.0.0.1:6379/0"

CELERY_ACCEPT_CONTENT = ["json"]

CELERY_TASK_SERIALIZER = "json"

CELERY_RESULT_SERIALIZER = "json"

CELERY_TIMEZONE = "UTC"
```

If using django-celery-beat:

Add to INSTALLED_APPS:

```python
"django_celery_beat",
```

Run migration:

```bash
python manage.py migrate
```

---

# 6. Create Logs Directory

```bash
mkdir -p /root/project_name/logs/celery
```

---

# 7. Install Supervisor

Install Supervisor:

```bash
sudo apt install supervisor -y
```

Enable:

```bash
sudo systemctl enable supervisor
sudo systemctl start supervisor
```

---

# 8. Create Supervisor Config

Create file:

```bash
sudo nano /etc/supervisor/conf.d/project_name.conf
```

---

# Celery Worker

```ini
[program:project_name-celery-worker]

command=/root/project_name/venv/bin/celery -A project_name worker --loglevel=info

directory=/root/project_name

environment=PYTHONPATH="/root/project_name",DJANGO_SETTINGS_MODULE="project_name.settings"

user=root

autostart=true
autorestart=true

stderr_logfile=/root/project_name/logs/celery/worker.err.log
stdout_logfile=/root/project_name/logs/celery/worker.out.log
```

---

# Celery Beat

```ini
[program:project_name-celery-beat]

command=/root/project_name/venv/bin/celery -A project_name beat --loglevel=info

directory=/root/project_name

environment=PYTHONPATH="/root/project_name",DJANGO_SETTINGS_MODULE="project_name.settings"

user=root

autostart=true
autorestart=true

stderr_logfile=/root/project_name/logs/celery/beat.err.log
stdout_logfile=/root/project_name/logs/celery/beat.out.log
```

---

# 9. Reload Supervisor

```bash
sudo supervisorctl reread

sudo supervisorctl update

sudo supervisorctl start project_name-celery-worker

sudo supervisorctl start project_name-celery-beat
```

Check status:

```bash
sudo supervisorctl status
```

---

# 10. Restart Commands

Restart worker:

```bash
sudo supervisorctl restart project_name-celery-worker
```

Restart beat:

```bash
sudo supervisorctl restart project_name-celery-beat
```

Restart all:

```bash
sudo supervisorctl restart all
```

---

# Local Development Setup

Install Redis locally.

Ubuntu:

```bash
sudo apt install redis-server -y
```

Mac:

Use Homebrew:

```bash
brew install redis
```

Windows:

Use Docker Desktop or WSL.

---

# Run Redis Locally

```bash
redis-server
```

or:

```bash
sudo systemctl start redis-server
```

---

# Run Celery Worker Locally

Open terminal 1:

```bash
celery -A project_name worker -l info
```

---

# Run Celery Beat Locally

Open terminal 2:

```bash
celery -A project_name beat -l info
```

---

# Run Django

Open terminal 3:

```bash
python manage.py runserver
```

Now Django + Redis + Celery are running locally.

```
```
