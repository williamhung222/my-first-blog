# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Django 2.0 blog project following the Django Girls tutorial structure. SQLite is the backing database (`db.sqlite3` at repo root). Python environment is expected in a `myvenv/` virtualenv (gitignored).

## Common Commands

All commands are run from the repo root with the virtualenv activated.

- Run the dev server: `python manage.py runserver`
- Apply migrations: `python manage.py migrate`
- Create migrations after model changes: `python manage.py makemigrations blog`
- Open the Django shell: `python manage.py shell`
- Create an admin user: `python manage.py createsuperuser`
- Collect static files into `/static`: `python manage.py collectstatic`
- Run all tests: `python manage.py test`
- Run a single app's tests: `python manage.py test blog`
- Run a single test: `python manage.py test blog.tests.TestClassName.test_method`

## Architecture

Two Python packages make up the project:

- `mysite/` — Django project package. `settings.py` wires in the `blog` app, SQLite, and a project-level `templates/` dir (`BASE_DIR/templates`). `urls.py` is the root URLconf and currently only exposes `/admin/`; the blog app has no URLs wired up yet. `wsgi.py` is the WSGI entry point.
- `blog/` — Django app. `models.py` defines a single `Post` model (author FK to `auth.User`, title, text, `create_date`, `published_date`, and a `publish()` method that stamps `published_date` with `timezone.now()`). `admin.py` registers `Post` with the Django admin. `views.py` and `tests.py` are scaffolds only. Schema lives in `blog/migrations/0001_initial.py`.

When adding user-facing pages: add a `blog/urls.py`, include it from `mysite/urls.py` (e.g. `path('', include('blog.urls'))`), add views in `blog/views.py`, and put templates under `blog/templates/blog/` (app template loading is on via `APP_DIRS=True`) or the project-level `templates/` directory configured in settings.

## Conventions & Gotchas

- `mysite/settings.py` ships with `DEBUG = True`, a committed `SECRET_KEY`, and `TIME_ZONE = 'Hongkong'` — these are tutorial defaults, not production values.
- `ALLOWED_HOSTS` contains a literal `<your_username>.pythonanywhere.com` placeholder that must be replaced before any PythonAnywhere deploy.
- The ignore file is named `.gitignore.txt`, not `.gitignore`, so git is not actually honoring it. `db.sqlite3` is already committed as a result.
