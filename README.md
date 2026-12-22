# Construction Assistance

A Django application for connecting construction contractors with workers. Contractors can browse workers, send work requests, and provide feedback. Workers can register, review requests, and respond. The project also includes category and user management pages for administrators.

## Requirements

- Python 3.10 or newer
- pip
- MySQL and `mysqlclient` only if you choose MySQL instead of the default SQLite database

## Run locally on Windows

Open PowerShell in this folder and run:

```powershell
py -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
Copy-Item .env.example .env
python -c "import secrets; print(secrets.token_urlsafe(48))"
```

Copy the generated value into `DJANGO_SECRET_KEY` in `.env`. The application currently reads environment variables from the process, so set them in PowerShell before starting Django:

```powershell
Get-Content .env | Where-Object { $_ -match '^\s*[A-Za-z_][A-Za-z0-9_]*=' } | ForEach-Object {
    $name, $value = $_ -split '=', 2
    if ($value -and -not $value.StartsWith('#')) { Set-Item -Path "Env:$name" -Value $value }
}
python manage.py migrate
python manage.py runserver
```

Open <http://127.0.0.1:8000/> in your browser. Password-reset messages are printed in the terminal until SMTP credentials are configured. Account activation is not currently connected to the registration flow.

## Database

SQLite is the default and stores local data in `db.sqlite3`, which is excluded from Git. To use MySQL, install its driver with `python -m pip install mysqlclient`, then set `DB_ENGINE=django.db.backends.mysql` and provide `DB_NAME`, `DB_USER`, `DB_PASSWORD`, `DB_HOST`, and `DB_PORT` in your environment.

## Configuration

Copy `.env.example` to `.env` for reference, but do not commit `.env`. Set `DJANGO_DEBUG=false`, a unique `DJANGO_SECRET_KEY`, and the production hostname in `DJANGO_ALLOWED_HOSTS` before deploying. Configure `EMAIL_HOST_USER` and `EMAIL_HOST_PASSWORD` with a dedicated email app password if SMTP delivery is needed.

## Project layout

- `Construction_Assistance/` — Django settings and URL configuration
- `Construction_App/` — application models, views, forms, and migrations
- `templates/` — HTML templates
- `static/` — frontend assets
- `manage.py` — Django management commands

## Checks

```powershell
python manage.py check
python manage.py test
```

## Security note

Never commit real passwords, API keys, database files, or customer information. A Gmail app password was present in the original local settings file; revoke it in the Google Account security settings and create a new one only if SMTP email is required.
