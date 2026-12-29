# site-navia

Site public de NAVIA (coaching endurance, Noëlie Alexandre), hébergé sur GitHub Pages :
https://pitchoulie79.github.io/site-navia/

## Contenu du dépôt

Ce dépôt contient **le site construit** (sortie du build Astro), publié tel quel par GitHub Pages.
Il ne contient pas le code source Astro (pas de `package.json`, ni `src/`).

- `index.html`, `coaching-*/`, `confidentialite/`, `mentions-legales/` : pages HTML
- `_astro/` : CSS, images et polices du build
- `fonts/` : polices Open Sans
- `.nojekyll` : obligatoire — sans lui, GitHub Pages (Jekyll) ignore le dossier `_astro/` et le site s'affiche sans style ni images

## Règles de chemins

Le site est servi dans un sous-dossier (`/site-navia/`). Tous les liens et ressources internes
doivent commencer par `/site-navia/` (jamais `/...` à la racine du domaine).

## Avant mise en ligne publique

- Retirer `<meta name="robots" content="noindex, nofollow">` des pages HTML
- Remplacer le contenu de `robots.txt` (`Disallow: /`) par `User-agent: *` + `Allow: /`
