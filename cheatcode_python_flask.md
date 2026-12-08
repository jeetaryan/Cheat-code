# Python & Flask Cheat Sheet

Follow these steps in order from setting up a virtual environment to configuring SQLAlchemy, running migrations, and starting the server.

---

## Step 1: Create & Activate a Virtual Environment

Create an isolated Python environment inside your project folder:

```bash
python --version                   # Check installed Python version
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

## Step 2: Install Packages & Manage `requirements.txt`

### Fresh Project Setup

```bash
pip install Flask                  # Install Flask web framework
pip install Flask-SQLAlchemy       # Install SQLAlchemy ORM integration for Flask
pip install pymysql                # MySQL driver (or: pip install mysqlclient)
pip install Flask-Migrate          # Optional: database migrations (Alembic)
pip list                           # List all installed packages and versions
```

### Existing Project Setup (Install from `requirements.txt`)

```bash
pip install -r requirements.txt    # Install all packages listed in requirements.txt
```

Example `requirements.txt` format (`package_name==version_name`):

```text
Flask==3.0.0
Flask-JSON==0.4.0
```

---

## Step 3: Configure Flask App, SQLAlchemy & Routes (`app.py`)

```python
import datetime
from flask import Flask, jsonify
from flask_sqlalchemy import SQLAlchemy

app = Flask(__name__)

# Database URI syntax:
# app.config["SQLALCHEMY_DATABASE_URI"] = "mysql+pymysql://username:password@localhost/db_name"
app.config["SQLALCHEMY_DATABASE_URI"] = "mysql+pymysql://root:@localhost/flask"

# Necessary to suppress modification tracking warning:
app.config["SQLALCHEMY_TRACK_MODIFICATIONS"] = False

db = SQLAlchemy(app)


# Define a table model inside the database:
class Articles(db.Model):
    id = db.Column(db.Integer, primary_key=True)
    title = db.Column(db.String(200))
    body = db.Column(db.Text())
    date = db.Column(db.DateTime, default=datetime.datetime.now)

    def __init__(self, title, body):
        self.title = title
        self.body = body


# Return JSON response from a Flask route:
@app.route("/api/data")
def get_data():
    return jsonify({"data": "Result displays here."})
```

---

## Step 4: Create Database Tables / Run Migrations

### Option A — Quick Table Creation (No Migrations)

Run in Python shell (`python`) to create tables defined in your models:

```python
from app import app, db
with app.app_context():
    db.create_all()                # Creates missing tables in the database
```

### Option B — Using Flask-Migrate (Recommended for Schema Changes)

After initializing `Migrate(app, db)` in `app.py`, run in order:

```bash
flask --app app db init                        # 1. Create migrations/ folder (run once)
flask --app app db migrate -m "Initial table"  # 2. Detect model changes and create migration script
flask --app app db upgrade                     # 3. Apply migration changes to the database
```

> **Note:** Repeat `db migrate` followed by `db upgrade` whenever you change a model column or table.

---

## Step 5: Run the Flask Development Server

```bash
flask --app app run                # Start server at http://127.0.0.1:5000
flask --app app run --debug        # Run with auto-reload and interactive debugger
flask --app app run --port 8000    # Run on a custom port
python app.py                      # Alternative if app.run(debug=True) is in app.py
```

---

## Step 6: Export Dependencies Before Sharing or Deploying

```bash
pip freeze > requirements.txt      # Save exact package versions to requirements.txt
pip freeze > help.py               # Or export package list to another filename
```
