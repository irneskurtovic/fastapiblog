# FastAPI Blog

A full-stack blog application built with **FastAPI**, featuring a REST API and server-rendered pages. Users can create, browse, edit and delete posts, with all data stored in an async SQLAlchemy database.

> **Status:** in active development. Core features are working; authentication and more are on the way (see [Roadmap](#roadmap)).

## Tech stack

- **Backend:** FastAPI, Pydantic v2
- **Database:** SQLAlchemy 2 (async) with SQLite via `aiosqlite`
- **Frontend:** Jinja2 templates, Bootstrap 5, vanilla JavaScript
- **Tooling:** Python 3.14, [uv](https://docs.astral.sh/uv/)

## Features

- REST API for users and posts with full CRUD (`GET`, `POST`, `PUT`, `PATCH`, `DELETE`)
- Async database sessions injected through FastAPI dependencies
- Request and response validation with Pydantic schemas
- Server-rendered pages: home feed, single post and per-user post list
- Create, edit and delete posts from the UI through modals that call the API
- Custom error handling: JSON responses for the API, HTML error pages for the site
- Modular structure with `APIRouter` (`routers/users.py`, `routers/posts.py`)

## API overview

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/api/posts` | List all posts |
| `POST` | `/api/posts` | Create a post |
| `GET` | `/api/posts/{id}` | Get a post |
| `PUT` / `PATCH` | `/api/posts/{id}` | Update a post (full / partial) |
| `DELETE` | `/api/posts/{id}` | Delete a post |
| `POST` | `/api/users` | Create a user |
| `GET` | `/api/users/{id}` | Get a user |
| `GET` | `/api/users/{id}/posts` | List a user's posts |
| `PATCH` | `/api/users/{id}` | Update a user |
| `DELETE` | `/api/users/{id}` | Delete a user and their posts |

Interactive documentation is available at `/docs` (Swagger UI) once the app is running.

## Getting started

```bash
git clone https://github.com/irneskurtovic/fastapiblog.git
cd fastapiblog
mkdir -p media/profile_pics
uv sync
uv run fastapi dev main.py
```

The app runs at http://127.0.0.1:8000. The SQLite database (`blog.db`) is created automatically on first start.

## Roadmap

- [ ] User authentication (JWT) and protected endpoints
- [ ] Only allow authors to edit and delete their own posts
- [ ] Profile picture uploads
- [ ] Registration, login and account pages in the UI
- [ ] Pagination for the post feed
- [ ] Automated tests
