# Visual Prompt Builder

Un générateur de prompts visuels pour composer une direction artistique à partir d'un sujet et d'effets sélectionnés.

## Fonctionnalités

- 118 effets répartis en 14 catégories : réalisme, photographie, peau et détails organiques, lumière, couleurs, optique, matériaux, atmosphère, composition, styles et exclusions.
- Génération d'un prompt positif structuré en sections lisibles, dans un seul bloc à copier.
- Organisation des consignes par priorité : direction artistique, matières, lumière et atmosphère, couleurs, optique et composition, finition.
- Alertes déterministes pour certaines associations redondantes ou contradictoires. Elles signalent les combinaisons à vérifier sans supprimer automatiquement les choix.
- Effets dédiés à la saturation, aux finitions premium et luxe, à la réfraction, à la dispersion chromatique, aux caustiques, à l'iridescence, aux surfaces nacrées, au chrome et aux micro-rayures.
- Génération conditionnelle d'un prompt négatif : seules les exclusions associées aux effets choisis sont ajoutées.
- Ajout d'un sujet, d'éléments à préserver, d'une référence de direction artistique et d'exclusions personnalisées.
- Ciblage facultatif de certains effets sur une zone précise.
- Paramètres techniques séparés : proportions, dimensions personnalisées, transparence, format de fichier et animation.
- Quatre profils de départ : photographie réaliste, cinématique, illustration anime et CGI / 3D.
- Favoris et brouillon sauvegardés localement dans le navigateur. Aucune authentification, synchronisation serveur ou création de lien personnel n'est nécessaire.
- Copie des prompts en un clic et interface responsive.

## Données locales

Les favoris utilisent la clé locale `visualPromptBuilderFavoritesV1`. Le brouillon utilise `visualPromptBuilderDraftV1`. Ces données restent dans le stockage local du navigateur et ne sont pas envoyées au dépôt GitHub ni à un serveur. Elles ne sont donc pas synchronisées entre appareils et peuvent être effacées si l'utilisateur supprime les données du site.

## Publication

Le site est un projet statique (HTML, CSS et JavaScript). Le workflow GitHub Actions situé dans `.github/workflows/deploy.yml` publie le contenu sur GitHub Pages à chaque push sur `main`.

Dans les paramètres du dépôt, vérifier que **Settings → Pages → Build and deployment → Source** est réglé sur **GitHub Actions**. Vérifier également que les workflows sont autorisés dans **Settings → Actions → General**.
