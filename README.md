# django-hit237-2026-practicals-week02

This repository now contains a Django project skeleton named `proj_blog`.

Installation and quick start (Windows PowerShell)

1. Create and activate a virtual environment:

```powershell
python -m venv venv
.\venv\Scripts\Activate.ps1
```

2. Upgrade pip and install dependencies:

```powershell
python -m pip install --upgrade pip
pip install -r requirements.txt
```

3. Apply database migrations (initializes SQLite database):

```powershell
python manage.py migrate
```

4. Run the development server:

```powershell
python manage.py runserver
```

Open http://127.0.0.1:8000/ in your browser to verify the server is running.

Notes
- The virtual environment `venv` and the SQLite file `db.sqlite3` are excluded via `.gitignore`.
- No Django apps were created per instructions; only the `proj_blog` project skeleton exists.
- If you want the exact Django version installed here, run `pip freeze > requirements.txt` after installing.
