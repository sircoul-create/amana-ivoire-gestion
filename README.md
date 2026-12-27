# Amana Ivoire Gestion

Site vitrine statique (une page HTML, sans étape de compilation).

- `public/` : le site (`index.html`, `logo.png`, `logo-mark.png`)
- `render.yaml` : configuration du site statique sur Render

## Mise en ligne sur Render

1. Dans Render : **New > Static Site**, puis choisir ce dépôt (branche `main`).
2. Laisser la commande de build vide et indiquer `public` comme dossier à publier.

## Aperçu local

    python3 -m http.server 8000 --directory public
