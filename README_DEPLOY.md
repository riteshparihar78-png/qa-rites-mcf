# QMS Portal — Render Deployment Patch (Merged)

These files are added to your project so Render deployments are plug-and-play.

## Use
1) If your project package is not `backend`, set **DJANGO_SETTINGS_MODULE** in Render to `yourpkg.settings`.
2) Build: `pip install -r requirements.txt`
3) Start: `gunicorn wsgi_entry:application --preload --timeout 120`
4) First deploy runs migrations & collectstatic automatically.
5) Endpoints: `/admin/`, `/api/` (if configured).

If you hit `ModuleNotFoundError`, just fix **DJANGO_SETTINGS_MODULE**.
