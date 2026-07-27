# Documentación — Vehicle Rental (Sunsetrent)

Guía de usuario completa del módulo Odoo "vehicle_rental". Construida con [MkDocs Material](https://squidfunk.github.io/mkdocs-material/) y publicada en GitHub Pages.

## Desarrollo local

```bash
uv sync
uv run mkdocs serve
```

Abrí http://127.0.0.1:8000

## Publicación

Cada push a `main` dispara `.github/workflows/deploy.yml`, que construye el sitio y lo publica en la rama `gh-pages`. La primera vez hay que habilitar GitHub Pages en el repo (Settings → Pages → Source: `gh-pages` branch).

Sitio: https://cositt.github.io/documentacion_vehicle_rental/
