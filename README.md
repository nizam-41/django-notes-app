# Simple Notes App for TWS Community
This is a simple notes app built with React and Django.

## Requirements
1. Python 3.9
2. Node.js
3. React

## Installation
1. Clone the repository
```
git clone https://github.com/LondheShubham153/django-notes-app.git
```

2. Build the app
```
docker build -t notes-app .
```

3. Run the app
```
docker run -d -p 8000:8000 notes-app:latest
```

## Nginx

Install Nginx reverse proxy to make this application available

`sudo apt-get update`
`sudo apt install nginx`


## Local database credentials

Copy `.env.example` to `.env`. Set `MYSQL_ROOT_PASSWORD`, `DB_USER`, `DB_PASSWORD` with local values. Use a dedicated application account and distinct root and application passwords. Start with `docker compose config --quiet` and `docker compose up -d`. Existing MySQL volumes retain their configured users and passwords. Create or rotate the matching account before switching an existing installation.

Run `docker compose exec django_app python manage.py migrate` to initialize the schema and `docker compose exec django_app python manage.py createsuperuser` to create a local admin. The app container already runs migrations on startup.

Set `DJANGO_SECRET_KEY` to a fresh, randomly generated secret. Set `DJANGO_ALLOWED_HOSTS` to a comma-separated list of hostnames for your deployment. Keep `DJANGO_DEBUG=false` on public deployments. Configure HTTPS and review proxy headers, CSRF trusted origins and secure cookies before production use.
