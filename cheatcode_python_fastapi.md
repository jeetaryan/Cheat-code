# Python & FastAPI Cheat Sheet

Follow these steps in order from setting up a virtual environment to running FastAPI, managing database migrations, testing, and deploying to production.

---

## Step 1: Create & Activate a Virtual Environment

Create an isolated Python environment inside your project folder:

```bash
python --version                   # Check installed Python version (3.9+ recommended)
python -m venv venv                # 1. Create virtual environment named 'venv'
```

Activate `venv` before installing packages (choose your terminal):

```bash
# Windows (PowerShell):
.\venv\Scripts\Activate.ps1

# Windows (Command Prompt / CMD):
venv\Scripts\activate.bat

# Windows (Git Bash) / Linux / macOS:
source venv/Scripts/activate       # On Linux/macOS: source venv/bin/activate
```

```bash
deactivate                         # Exit virtual environment when done
```

---

## Step 2: Install FastAPI & Common Packages

### Fresh Project Setup

```bash
pip install "fastapi[standard]"    # Install FastAPI + FastAPI CLI + Uvicorn + email-validator
pip install sqlalchemy pymysql     # Optional: ORM + MySQL driver (or psycopg[binary] for PostgreSQL)
pip install alembic                # Optional: database schema migrations for SQLAlchemy
pip install pydantic-settings      # Optional: manage .env configuration cleanly
pip install pytest httpx           # Optional: automated API testing with TestClient
pip list                           # Verify installed packages and versions
```

### Existing Project Setup (Install from `requirements.txt`)

```bash
pip install -r requirements.txt    # Install all pinned dependencies
```

---

## Step 3: Create a Starter FastAPI App (`main.py`)

```python
from fastapi import FastAPI, HTTPException, status
from pydantic import BaseModel

app = FastAPI(title="My FastAPI App", version="1.0.0")


class ItemCreate(BaseModel):
    name: str
    price: float
    in_stock: bool = True


@app.get("/")
def read_root():
    return {"message": "FastAPI is running"}


@app.get("/items/{item_id}")
def get_item(item_id: int, q: str | None = None):
    if item_id <= 0:
        raise HTTPException(status_code=404, detail="Item not found")
    return {"item_id": item_id, "query": q}


@app.post("/items", status_code=status.HTTP_201_CREATED)
def create_item(item: ItemCreate):
    return {"created": item}
```

---

## Step 4: Run in Development Mode & Open Docs

```bash
fastapi dev main.py                # 1. Start dev server with auto-reload at http://127.0.0.1:8000
fastapi dev main.py --port 8080    # 1b. Run dev server on a custom port
```

Alternative direct Uvicorn command (if `fastapi-cli` is not installed):

```bash
uvicorn main:app --reload          # Run Uvicorn with auto-reload
```

Interactive API documentation URLs (generated automatically):
- **Swagger UI:** `http://127.0.0.1:8000/docs`
- **ReDoc:** `http://127.0.0.1:8000/redoc`
- **OpenAPI JSON:** `http://127.0.0.1:8000/openapi.json`

---

## Step 5: Database Migrations with Alembic (SQLAlchemy)

Run these commands in order when using SQLAlchemy models:

```bash
alembic init alembic                                  # 1. Initialize Alembic folder & alembic.ini (once)
# 2. Set `sqlalchemy.url` in alembic.ini and `target_metadata = Base.metadata` in alembic/env.py
alembic revision --autogenerate -m "Initial tables"   # 3. Generate migration script from model changes
alembic upgrade head                                  # 4. Apply pending migrations to the database
```

Useful Alembic maintenance commands:

```bash
alembic current                    # Show current applied migration revision
alembic history                    # List all migration revisions
alembic downgrade -1               # Roll back the last applied migration
alembic downgrade base             # Revert all migrations
```

---

## Step 6: Run Automated Tests (`pytest`)

Example test in `test_main.py`:

```python
from fastapi.testclient import TestClient
from main import app

client = TestClient(app)


def test_read_root():
    response = client.get("/")
    assert response.status_code == 200
    assert response.json() == {"message": "FastAPI is running"}
```

Run tests from the terminal:

```bash
pytest                             # Run all test_*.py files
pytest -v                          # Verbose output showing each test name and result
```

---

## Step 7: Freeze Dependencies & Run in Production

```bash
pip freeze > requirements.txt      # 1. Save exact package versions before deploying
fastapi run main.py                # 2a. Start production server (binds 0.0.0.0:8000, no reload)
fastapi run main.py --port 8080    # 2b. Run production server on a custom port
```

Alternative multi-worker Uvicorn command (Linux/containers):

```bash
uvicorn main:app --host 0.0.0.0 --port 8000 --workers 4   # Run with 4 worker processes
```
