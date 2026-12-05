# AGENTS-PORTABLE.md — génération du README

> Fichier d'instructions **à copier à la racine de chaque projet**, aux côtés du
> dossier `assets/docs/`. Tu peux le renommer `AGENTS.md` une fois en place.

---

## Déclencheur

Quand l'utilisateur écrit quelque chose comme :

> « Réfère-toi à **LOGICIEL-PREMIUM.md** pour rédiger le README de ce projet »
> « Rédige le README de ce projet avec **LOGICIEL** »

…il désigne un **gabarit à suivre** : tu dois le **lire** et produire le
`README.md` du projet en t'y conformant.

## Où sont les fichiers (dans un projet)

| Élément | Emplacement |
|---|---|
| Le **gabarit choisi** (copie) | `assets/docs/<NOM>.md` — ex. `assets/docs/LOGICIEL-PREMIUM.md` |
| Les **éléments visuels** (assets) | `assets/docs/` (noms fixes, voir plus bas) |
| La **sortie** | `README.md` à la racine du projet |

> Si le gabarit n'est pas trouvé dans `assets/docs/`, cherche-le par son nom à la
> racine puis dans le projet avant de demander à l'utilisateur.

## Éléments disponibles dans `assets/docs/`

| Fichier | Rôle | Requis |
|---|---|---|
| `banner.webp` | Bannière **mode sombre** | Oui |
| `banner_light.webp` | Bannière **mode clair** | Premium |
| `separator.svg` | Trait fin dégradé (`#688ED6` à éditer) | Premium |
| `windows.svg` | Bouton « Download for Windows » | Oui |
| `logo.svg` | Logo carré (alternative) | Non |
| `demo.gif` | Démo animée | Non |

Les chemins dans le README restent **relatifs** : `assets/docs/...`.

## Procédure

1. **Lire** le gabarit (`assets/docs/<NOM>.md`).
2. **Collecter** les valeurs :
   - `{{APP_NAME}}` — nom du projet.
   - `{{GITHUB_USER}}` — compte GitHub (défaut : `DjoAHP`).
   - `{{GITHUB_REPO}}` — dépôt (déduire via `git remote -v`).
   - `{{ACCENT_COLOR}}` — couleur d'accent (défaut : `688ED6`).
   - `{{TAGLINE}}` — accroche courte (2 lignes max).
   - `{{DESCRIPTION}}` — paragraphe de présentation.
   - La **stack technique** (badges) et les **fonctionnalités** (tableau, premium).
3. **Déduire** ce qui est factuel : nom (via `package.json` / fichiers), stack,
   dépôt (`git remote`).
4. **Demander** ce qui est subjectif : tagline, description, couleur d'accent.
   **Ne jamais inventer silencieusement** — signale toute valeur devinée.
5. **Remplacer tous les jetons** `{{...}}` (format compact, sans espace interne).
6. **Écrire** `README.md` à la racine du projet.
7. **Vérifier** qu'aucun `{{...}}` ne subsiste (rechercher `{{`).
8. **Signaler** à la fin : valeurs utilisées, valeurs à confirmer, et rappeler que
   le dépôt doit être **public** pour les badges dynamiques.

## GIF de démo (optionnel)

Le bloc gif du gabarit ne s'affiche que si `assets/docs/demo.gif` existe.
S'il est absent, **supprime le bloc gif** au lieu de laisser une image cassée.

## Règles et pièges

- **Aucun `{{...}}` non rempli** dans le README final.
- **Dépôt public requis** : sur un dépôt privé, les badges Shields.io dynamiques
  affichent « repo not found ».
- **Bannière clair/sombre** : `#gh-light-mode-only` / `#gh-dark-mode-only`
  n'agissent que sur GitHub (invisibles en aperçu local).
- **Cache GitHub** : après avoir changé une image, ajouter `?v=N` à son URL.
- **Aperçu d'un gabarit** : un fichier *gabarit* (dans `assets/docs/` ou
  `templates/`) affiche ses images **cassées** sur GitHub, car ses chemins
  (`assets/docs/...`) sont relatifs à la **racine** du projet. C'est **normal** :
  le rendu réel s'obtient une fois le contenu copié en `README.md` à la racine.
- `separator.svg` porte `#688ED6` en dur → l'éditer si l'accent change.
- **Interdit** par GitHub : `<style>`, `<script>`, `<iframe>`.
- **Séparateurs** : toujours `width="100%" height="4"`.

## Correspondance déclencheur → gabarit

| L'utilisateur dit… | Fichier dans `assets/docs/` |
|---|---|
| « LOGICIEL » (seul) | `LOGICIEL.md` (sobre) |
| « LOGICIEL-PREMIUM », « premium » | `LOGICIEL-PREMIUM.md` (riche) |
| « Applications », « Site » | *à venir* — prévenir l'utilisateur |
