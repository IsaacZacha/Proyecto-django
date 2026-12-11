# Proyecto-django

Antes de ejecutar el proyecto, configura la variable de entorno `DJANGO_SECRET_KEY` con una clave aleatoria. En PowerShell:

```powershell
$env:DJANGO_SECRET_KEY = (python -c "import secrets; print(secrets.token_urlsafe(50))")
python manage.py runserver
```
