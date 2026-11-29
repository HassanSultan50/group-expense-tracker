# Self-Describing Hypermedia REST API with Schema-Driven React Client

A full-stack application for tracking and splitting shared expenses within groups — think "who owes whom" for roommates, trips, and shared budgets. It pairs a hypermedia-driven REST API (Flask) with a React single-page client.

## What it does & why

Splitting group expenses by hand is error-prone. This project models **users**, **groups**, **expenses**, and **per-participant shares**, then exposes them through a clean REST API that computes balances between members. The API is **HATEOAS-compliant**: every response embeds hypermedia controls (using the Mason format) describing the actions a client can take next, so the front end discovers available operations and their input schemas dynamically instead of hardcoding endpoints.

## Tech stack

**Backend**
- Python 3 · Flask · Flask-RESTful
- SQLAlchemy ORM (SQLite by default)
- Flask-Caching · Flask-CORS
- Mason hypermedia format (HATEOAS) with JSON-Schema-driven controls
- pytest + coverage for tests; pylint / black / mypy for quality
- Gunicorn + Docker for deployment

**Frontend** (`client/`)
- React 19 · Vite
- React Router · Axios
- A schema-driven `HypermediaForm` that renders forms from the API's hypermedia controls

## Project structure

```
expenses/        Flask app: models, REST resources, hypermedia builders, utils
client/          React + Vite single-page client
tests/           pytest suite (database + API resource tests)
docs/            API documentation
Dockerfile       Container build for the API
requirements.txt Backend dependencies
```

## Setup & run

### Backend API

```bash
# from the repo root
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate
pip install -r requirements.txt

export FLASK_APP=expenses        # Windows: set FLASK_APP=expenses
flask init-db                    # initialize the database
flask testgen                    # (optional) seed sample data

export FLASK_DEBUG=1             # optional, dev mode
flask run                        # serves on http://localhost:5000
```

### Frontend client

```bash
cd client
npm install
cp .env.example .env             # set VITE_API_BASE_URL to your API URL
npm run dev                      # serves on http://localhost:5173
```

### Tests

```bash
python -m pytest                 # full suite
python -m pytest tests/db_test.py
```

## API overview

Authentication uses API keys passed in the `X-API-Key` header (issued when a user is created).

| Resource | Endpoints |
|---|---|
| Users | `GET/POST /api/users/`, `GET/PUT/DELETE /api/users/<id>` |
| Groups | `GET/POST /api/groups/`, `GET/PUT/DELETE /api/groups/<id>` |
| Group members | `GET/POST /api/groups/<id>/members/`, `DELETE /api/groups/<id>/members/<user_id>` |
| Expenses | `GET/POST /api/groups/<id>/expenses/`, `GET/PUT/DELETE /api/expenses/<id>` |
| Participants | `GET /api/expenses/<id>/participants/` |

Every resource response includes a `@controls` block advertising `self`, `update`, `delete`, related sub-resources, and the JSON schema for write operations — making the API self-documenting and navigable.

## My role

This was a **team project** (4 students) for the *Programmable Web Project* course at the University of Oulu (Spring 2025). I was the **primary developer**, leading the design and implementation of the Flask REST API, the SQLAlchemy data model, the Mason hypermedia/HATEOAS layer, and the React client integration.

## License

See [LICENSE](LICENSE). Built for educational purposes as part of university coursework.
