# AGENTS.md

> **Mode d'emploi pour les agents IA (OpenCode, etc.)**
> Ce dépôt contient des **gabarits d'en-tête README** réutilisables pour mes projets.

---

## 1. Le déclencheur (à retenir)

Quand l'utilisateur écrit quelque chose comme :

> « Réfère-toi à **LOGICIEL-PREMIUM.md** pour rédiger le README du projet »
> « Utilise le gabarit **LOGICIEL** pour le README »
> « Fais le README avec le template **premium** »

… il ne parle **pas** d'un fichier à modifier, mais d'un **gabarit à suivre**.
L'agent doit **lire ce gabarit** et **rédiger le `README.md` du projet courant**
en s'y conformant.

Dans un **nouveau projet**, la copie du gabarit se trouve dans **`assets/docs/`**
(ex. `assets/docs/LOGICIEL-PREMIUM.md`), aux côtés des éléments visuels. Le
fichier **`AGENTS-PORTABLE.md`** de ce dépôt est la version courte à copier dans
le projet pour que l'agent y connaisse cette procédure.

## 2. Correspondance déclencheur → gabarit

| L'utilisateur dit… | Gabarit à lire | Nature |
|---|---|---|
| « LOGICIEL » (seul) | `templates/LOGICIEL.md` | Sobre |
| « LOGICIEL-PREMIUM », « premium » | `templates/LOGICIEL-PREMIUM.md` | Riche |
| « Applications » *(à venir)* | — | PWA / SaaS |
| « Site internet » / « vitrine » *(à venir)* | — | Site web |

> Les gabarits « Applications » et « Sites internet » ne sont **pas encore créés**.
> Si l'utilisateur les demande, le signaler avant de continuer.

## 3. Procédure de génération d'un README

1. **Lire** le gabarit choisi (dans un projet : `assets/docs/<NOM>.md` ; dans ce
   dépôt-ci : `templates/<NOM>.md`).
2. **Collecter** les valeurs nécessaires :
   - `{{APP_NAME}}` — nom de l'application / du projet.
   - `{{GITHUB_USER}}` — compte GitHub (ici : `DjoAHP`).
   - `{{GITHUB_REPO}}` — nom du dépôt.
   - `{{ACCENT_COLOR}}` — couleur d'accent (défaut : `688ED6`).
   - `{{TAGLINE}}` — accroche courte (2 lignes max).
   - `{{DESCRIPTION}}` — paragraphe de présentation.
   - La **stack technique** (lignes de badges tech stack).
   - Les **fonctionnalités** (lignes du tableau, gabarit premium).
3. **Déduire** ce qui peut l'être en lisant le projet (nom, stack via
   `package.json` / fichiers, dépôt via `git remote`).
4. **Demander** à l'utilisateur ce qui reste inconnu et **subjectif**
   (tagline, description, couleur). **Ne jamais inventer silencieusement** :
   si une valeur est devinée, le **signaler** explicitement.
5. **Remplacer tous les jetons** `{{...}}` par les valeurs.
6. **Copier le dossier `assets/docs/`** dans le projet (noms de fichiers identiques).
7. **Vérifier** qu'aucun `{{...}}` ne subsiste (rechercher `{{`).
8. **Signaler** à la fin : les valeurs utilisées, celles à confirmer, et le fait
   que le dépôt doit être **public** pour les badges dynamiques.

## 4. Jetons (placeholders)

Toujours au format **compact** `{{NOM}}` (pas d'espace à l'intérieur).

| Jeton | Rôle |
|---|---|
| `{{APP_NAME}}` | Nom de l'app (titre + `alt` des images) |
| `{{GITHUB_USER}}` | Compte GitHub propriétaire |
| `{{GITHUB_REPO}}` | Dépôt GitHub |
| `{{ACCENT_COLOR}}` | Couleur d'accent (badge de version) |
| `{{TAGLINE}}` | Accroche courte |
| `{{DESCRIPTION}}` | Paragraphe de description |

Les blocs **variables** (composés projet par projet) sont **des exemples in-line
à remplacer**, pas des jetons littéraux :
- **badges tech stack** — 3 à 6 badges avec logos (`?logo=…`).
- **tableau de fonctionnalités** — une ligne par fonctionnalité (emoji + nom + description).

## 5. Convention des assets (`assets/docs/`, noms fixes)

| Fichier | Rôle | Gabarit concerné |
|---|---|---|
| `banner.webp` | Bannière **mode sombre** | Tous |
| `banner_light.webp` | Bannière **mode clair** | Premium |
| `separator.svg` | Trait fin dégradé (couleur `#688ED6` à éditer) | Premium |
| `windows.svg` | Bouton « Download for Windows » | Tous |
| `logo.svg` | Logo carré (alternative) | Optionnel |
| `demo.gif` | Démo animée | Optionnel |

Les **chemins restent relatifs et identiques** d'un dépôt à l'autre.

## 6. Règles et pièges

- **Aucun `{{...}}` non rempli** dans le README final.
- **Dépôt public requis** pour les badges dynamiques Shields.io (données publiques
  uniquement). Sur un dépôt privé, le badge affiche « repo not found ».
- **Bannière clair/sombre** : les fragments `#gh-light-mode-only` /
  `#gh-dark-mode-only` n'agissent que sur GitHub (sans effet en aperçu local).
- **Cache GitHub** : après avoir remplacé une image, ajouter un suffixe `?v=N`
  sur l'URL pour forcer le rechargement.
- **Aperçu d'un gabarit** : un fichier *gabarit* (`templates/<NOM>.md`) affiche
  ses images **cassées** sur GitHub, car ses chemins (`assets/docs/...`) sont
  relatifs à la **racine** du projet — GitHub les résout en
  `templates/assets/docs/...` (404). C'est **normal** : le rendu réel se voit
  une fois le contenu placé en `README.md` à la racine (cf. `README-PREMIUM.md`).
- **Une seule couleur d'accent** par README ; `separator.svg` porte `#688ED6` en
  dur → l'éditer si l'accent change.
- **Ne pas** utiliser `<style>`, `<script>`, `<iframe>` (interdits par GitHub).
- **Séparateurs** : toujours affichés avec `width="100%" height="4"` pour rester fins.

## 7. Application à ce dépôt

Ce dépôt sert lui-même de **banc d'essai** :
- `README.md` — instance **réelle** du gabarit premium (le dépôt s'auto-valide).
- `README-PREMIUM.md` — seconde instance d'exemple.
- Toute modification d'un gabarit **doit être vérifiée sur GitHub** (rendu réel :
  clair/sombre, badges, alertes), car les badges dynamiques et les fragments de
  thème ne s'affichent qu'en ligne.

## 8. Structure du dépôt

```
templates/       # Les gabarits (sources de vérité)
  LOGICIEL.md            # sobre
  LOGICIEL-PREMIUM.md    # riche
assets/docs/     # Les assets à noms fixes (bannière, bouton, séparateur, gif…)
AGENTS.md        # Ce fichier (mode d'emploi, ici)
AGENTS-PORTABLE.md  # Version courte à copier dans chaque projet
README.md        # Instance réelle (premium)
README-PREMIUM.md
PREVIEW.md       # Aperçu des techniques
docs/superpowers/
  specs/         # Conceptions
  plans/         # Plans d'implémentation
```
