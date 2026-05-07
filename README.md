# PSUSphere Containerized Project

This repository contains the Docker configuration for the PSUSphere project.

## For Developers (Building from Source)
1. Ensure Docker Desktop is running.
2. Run `docker-compose up --build -d` in the root directory.
3. Access at `http://localhost:8000`.

## For Clients (Pulling from Docker Hub)
1. Navigate to the `for_client` folder.
2. Run `docker-compose up -d`.
3. The image will be pulled automatically from `edbertisabelo/django-app:latest`.
4. Access at `http://localhost:8000`.

## Initial Setup
To create an admin account, run:
`docker-compose exec web python manage.py createsuperuser`