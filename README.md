

## Local database credentials

Copy `.env.example` to `.env`. Set `MYSQL_ROOT_PASSWORD`, `DB_USER`, `DB_PASSWORD` with local values. Use a dedicated application account and distinct root and application passwords. Start with `docker compose config --quiet` and `docker compose up -d`. Existing MySQL volumes retain their configured users and passwords. Create or rotate the matching account before switching an existing installation.

Run `docker compose exec django_app python manage.py migrate` to initialize the schema and `docker compose exec django_app python manage.py createsuperuser` to create a local admin. The app container already runs migrations on startup.
