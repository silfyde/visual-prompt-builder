# Visual Prompt Builder

Un générateur de prompts visuels pour composer un rendu à partir d'effets sélectionnés.

## Fonctionnalités

- Sélection d'effets graphiques par catégorie.
- Génération d'un prompt positif.
- Génération conditionnelle d'un prompt négatif : seules les exclusions associées aux effets choisis sont ajoutées.
- Ajout d'un sujet, d'éléments à préserver et d'exclusions personnalisées.
- Copie des prompts en un clic.
- Interface responsive, dans la charte graphique de Drisnel's Univers.

## Publication

Le site est un projet statique (HTML, CSS et JavaScript). Le workflow GitHub Actions situé dans `.github/workflows/deploy.yml` publie le contenu sur GitHub Pages à chaque push sur `main`.

Dans les paramètres du dépôt, vérifier que **Settings → Pages → Build and deployment → Source** est réglé sur **GitHub Actions**. Vérifier également que les workflows sont autorisés dans **Settings → Actions → General**.
