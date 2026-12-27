# Amana Ivoire Gestion

Site vitrine statique (HTML et CSS, sans étape de compilation).

- `public/` : le site (`index.html`, `style.css`, `favicon.svg`)
- `render.yaml` : configuration du site statique sur Render

## Mise en ligne sur Render

1. Dans Render : **New > Blueprint**, puis choisir ce dépôt.
2. Render lit `render.yaml` et publie le dossier `public/`.
3. Chaque commit sur `main` met le site à jour.

## Aperçu local

    python3 -m http.server 8000 --directory public
