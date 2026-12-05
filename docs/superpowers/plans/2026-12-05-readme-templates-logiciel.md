# Templates README (Logiciel) — Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Créer un gabarit d'en-tête README réutilisable pour les dépôts de logiciels, puis le tester en conditions réelles via un dépôt GitHub public avec une release.

**Architecture:** Un fichier modèle à copier-coller (`templates/LOGICIEL.md`) utilisant des jetons `{{...}}` et des assets à noms fixes (`assets/docs/`). Le dépôt `Template` sert lui-même de banc d'essai : son `README.md` est construit depuis le gabarit et pointe sur lui-même, ce qui permet de valider le rendu réel des badges dynamiques sur GitHub.

**Tech Stack:** Markdown, HTML inline, Shields.io (badges), SVG, Git + GitHub CLI (`gh`).

**Référence spec :** `docs/superpowers/specs/2026-12-05-readme-templates-logiciel-design.md`

**Note méthodologique :** ce projet ne contient pas de code exécutable ; « tester » = observer le rendu sur GitHub (badges, images, mise en page). Là où un plan classique écrirait « test unitaire », ce plan écrit « vérification du rendu ». Chaque tâche se termine par un commit.

---

## Structure des fichiers

| Fichier | Responsabilité |
|---|---|
| `templates/LOGICIEL.md` | Le gabarit réutilisable (en-tête seul + jetons `{{...}}`). Source de vérité. |
| `README.md` | Banc d'essai : instance **réelle** du gabarit, remplie pour le dépôt `README-templates`. |
| `assets/docs/*` | Assets à noms fixes (bannière, logo, bouton Windows, gif). |
| `docs/superpowers/specs/*` | Documents de conception. |
| `docs/superpowers/plans/*` | Ce plan. |
| `BRAINSTORM_PLAN.md` | Notes de brainstorming (temporaire). |

---

## Task 1: Réorganiser les fichiers (préparer le dépôt)

**Files:**
- Create: `templates/LOGICIEL.md` (déplacement de `LOGICIEL_temp.md`)
- Delete: `LOGICIEL_temp.md`

- [x] **Step 1: Vérifier l'état de départ** ✅ (vérifié 2026-12-05)

Run: `ls -la /mnt/c/dev/ASSETS_RELEASE_gh/Template`
Expected: présence de `LOGICIEL_temp.md`, `assets/`, `docs/`, `BRAINSTORM_PLAN.md`, pas encore de `templates/`.

- [x] **Step 2: Créer le dossier templates et déplacer le gabarit** ✅

Run: `cd /mnt/c/dev/ASSETS_RELEASE_gh/Template && mkdir -p templates && git mv LOGICIEL_temp.md templates/LOGICIEL.md 2>/dev/null || mv LOGICIEL_temp.md templates/LOGICIEL.md`
Expected: `templates/LOGICIEL.md` existe, `LOGICIEL_temp.md` n'existe plus à la racine.
(Note : `git mv` échoue tant que le dépôt n'existe pas → le `|| mv` prend le relais.)

- [x] **Step 3: Vérifier** ✅

Run: `ls -R /mnt/c/dev/ASSETS_RELEASE_gh/Template/templates && ls /mnt/c/dev/ASSETS_RELEASE_gh/Template/LOGICIEL_temp.md 2>&1`
Expected: `templates/LOGICIEL.md` listé ; `LOGICIEL_temp.md` → « No such file ».

---

## Task 2: Écrire le gabarit définitif `templates/LOGICIEL.md`

**Files:**
- Modify (réécriture complète): `templates/LOGICIEL.md`

- [x] **Step 1: Remplacer le contenu par le gabarit validé** ✅

Écrire exactement ce contenu dans `templates/LOGICIEL.md` :

```html
<!--
  ============================================================
  EN-TÊTE README — GABARIT « LOGICIEL »
  Remplace tous les jetons {{...}} avant publication.
  Couleur par défaut : 688ED6 (à adapter à l'application).
  ============================================================
-->
<div align="center">
  <img src="assets/docs/banner.webp" alt="{{APP_NAME}}" width="100%">
  <h1>{{APP_NAME}}</h1>

  <p>
    <a href="https://github.com/{{GITHUB_USER}}/{{GITHUB_REPO}}/releases">
      <img
        src="https://img.shields.io/github/v/release/{{GITHUB_USER}}/{{GITHUB_REPO}}?label=version&color={{ACCENT_COLOR}}&filter=v*"
        alt="Version" />
    </a>
  </p>

  <p>
    <a href="https://github.com/{{GITHUB_USER}}/{{GITHUB_REPO}}/releases/latest">
      <img src="assets/docs/windows.svg" alt="Download for Windows" height="48">
    </a>
  </p>

  <p><strong>{{TAGLINE}}</strong></p>
</div>

<p align="center">
{{DESCRIPTION}}
</p>

<!-- Gif de démo (optionnel) : supprime ce bloc si tu n'as pas de démo. -->
<p align="center">
  <img src="assets/docs/demo.gif" alt="{{APP_NAME}} : {{TAGLINE}}" width="880">
</p>
```

- [x] **Step 2: Vérifier qu'aucun ancien contenu ne subsiste** ✅

Run: `grep -n 'MyTvPlayer\|ScreenCapt\|\[Nom' /mnt/c/dev/ASSETS_RELEASE_gh/Template/templates/LOGICIEL.md`
Expected: aucune sortie (tous les noms en dur et anciens jetons `[...]` ont disparu).

- [x] **Step 3: Vérifier la présence des 6 jetons** ✅

Run: `grep -o '{{[A-Z_]*}}' /mnt/c/dev/ASSETS_RELEASE_gh/Template/templates/LOGICIEL.md | sort -u`
Expected: `{{ACCENT_COLOR}}`, `{{APP_NAME}}`, `{{DESCRIPTION}}`, `{{GITHUB_REPO}}`, `{{GITHUB_USER}}`, `{{TAGLINE}}`.

---

## Task 3: Initialiser le dépôt Git et publier un premier commit

**Files:**
- Create: `.gitignore`
- Create (via `git init`): dépôt `.git/`

- [x] **Step 1: Créer un `.gitignore` minimal** ✅

Écrire dans `/mnt/c/dev/ASSETS_RELEASE_gh/Template/.gitignore` :

```gitignore
# OS / éditeurs
.DS_Store
Thumbs.db
*.swp

# Node (prépare le futur générateur)
node_modules/
```

- [x] **Step 2: Initialiser le dépôt Git** ✅

Run: `cd /mnt/c/dev/ASSETS_RELEASE_gh/Template && git init -b main`
Expected: « Initialized empty Git repository in .../Template/.git/ ».

- [x] **Step 3: Vérifier la branche** ✅

Run: `cd /mnt/c/dev/ASSETS_RELEASE_gh/Template && git branch --show-current`
Expected: `main`.

- [x] **Step 4: Premier commit** ✅ (726e5f2)

Run:
```bash
cd /mnt/c/dev/ASSETS_RELEASE_gh/Template
git add -A
git status --short
git commit -m "chore: initialisation du dépôt de templates README"
```
Expected: le commit inclut `templates/LOGICIEL.md`, `assets/docs/*`, `docs/superpowers/*`, `.gitignore`, `BRAINSTORM_PLAN.md`.

---

## Task 4: Écrire le README « banc d'essai » (instance du gabarit)

**Files:**
- Create: `README.md`

- [x] **Step 1: Construire le README depuis le gabarit, rempli pour CE dépôt** ✅

Valeurs : `APP_NAME` = `README Templates`, `GITHUB_USER` = `DjoAHP`, `GITHUB_REPO` = `README-templates`, `ACCENT_COLOR` = `688ED6`, `TAGLINE` = `Des en-têtes README réutilisables pour mes logiciels.`

Écrire dans `/mnt/c/dev/ASSETS_RELEASE_gh/Template/README.md` :

```html
<div align="center">
  <img src="assets/docs/banner.webp" alt="README Templates" width="100%">
  <h1>README Templates</h1>

  <p>
    <a href="https://github.com/DjoAHP/README-templates/releases">
      <img
        src="https://img.shields.io/github/v/release/DjoAHP/README-templates?label=version&color=688ED6&filter=v*"
        alt="Version" />
    </a>
  </p>

  <p>
    <a href="https://github.com/DjoAHP/README-templates/releases/latest">
      <img src="assets/docs/windows.svg" alt="Download for Windows" height="48">
    </a>
  </p>

  <p><strong>Des en-têtes README réutilisables pour mes logiciels.</strong></p>
</div>

<p align="center">
Ce dépôt est un banc d'essai : il sert à valider le rendu des gabarits de README
avant de les réutiliser sur mes vrais projets. Le contenu ci-dessus est une
instance réelle du gabarit <code>templates/LOGICIEL.md</code>, remplie avec les
jetons de ce dépôt. L'objectif est de vérifier concrètement, sur GitHub, que la
bannière s'affiche en pleine largeur, que le badge de version pointe sur la
dernière release, que le bouton Windows mène au téléchargement, et que la démo
animée s'intègre proprement dans la page.
</p>

<p align="center">
  <img src="assets/docs/demo.gif" alt="README Templates : Des en-têtes README réutilisables pour mes logiciels." width="880">
</p>

---

## Gabarits disponibles

- `templates/LOGICIEL.md` — en-tête pour un dépôt de **logiciel** (avec exécutable).

## Utilisation

1. Copier `templates/LOGICIEL.md` dans le nouveau dépôt.
2. Copier le dossier `assets/docs/` à la racine (mêmes noms de fichiers).
3. Remplacer tous les jetons `{{...}}` (nom, compte, dépôt, couleur, accroche, description).
```

- [x] **Step 2: Vérifier qu'il ne reste aucun jeton non rempli** ✅ (motif précis)

Run: `grep -nE '\{\{[A-Z_]+\}\}' /mnt/c/dev/ASSETS_RELEASE_gh/Template/README.md`
Expected: aucune sortie (exit 1).
NB : le motif cible les jetons réels `{{NOM}}` ; la mention de documentation
littérale `` `{{...}}` `` de la section « Utilisation » n'est pas comptée (motif trop large sinon).

- [x] **Step 3: Commit** ✅ (5f1c6de)

Run:
```bash
cd /mnt/c/dev/ASSETS_RELEASE_gh/Template
git add README.md
git commit -m "docs: README banc d'essai (instance du gabarit Logiciel)"
```

---

## Task 5: Créer le dépôt GitHub public et pousser

**Files:** aucun (opération distante)

- [x] **Step 1: Vérifier le nom disponible** ✅

Run: `gh repo view DjoAHP/README-templates 2>&1 | head -1`
Expected: « Could not resolve to a Repository » (nom libre). Si le nom est pris, choisir `DjoAHP/readme-templates` et adapter `GITHUB_REPO` dans `README.md`.

- [x] **Step 2: Créer le dépôt public et pousser en une commande** ✅

Run:
```bash
cd /mnt/c/dev/ASSETS_RELEASE_gh/Template
gh repo create DjoAHP/README-templates --public --source=. --remote=origin --push
```
Expected: message de création + push réussi ; la branche `main` est sur le distant.

- [x] **Step 3: Vérifier** ✅ (public, main à jour)

Run: `cd /mnt/c/dev/ASSETS_RELEASE_gh/Template && git remote -v && git log --oneline -1`
Expected: `origin` → `https://github.com/DjoAHP/README-templates.git` ; un commit récent listé.

---

## Task 6: Publier un tag et une Release (activer les badges dynamiques)

**Files:** aucun (opération distante)

- [x] **Step 1: Créer et pousser un tag `v0.1.0`** ✅

Run:
```bash
cd /mnt/c/dev/ASSETS_RELEASE_gh/Template
git tag -a v0.1.0 -m "Première version du banc d'essai"
git push origin v0.1.0
```
Expected: le tag est poussé.

- [x] **Step 2: Créer la Release GitHub associée** ✅

Run:
```bash
gh release create v0.1.0 --title "v0.1.0" --notes "Première version du banc d'essai des templates README."
```
Expected: l'URL de la release est affichée.

- [x] **Step 3: Vérifier que la release existe** ✅ (Latest)

Run: `gh release view v0.1.0 --json tagName,isLatest`
Expected: `{"tagName":"v0.1.0","isLatest":true}`.

---

## Task 7: Vérifier le rendu réel et ajuster

**Files:**
- Modify (si nécessaire): `README.md`, `templates/LOGICIEL.md`

- [x] **Step 1: Vérifier le badge de version** ✅ (v0.1.0)

Run: `curl -s "https://img.shields.io/github/v/release/DjoAHP/README-templates?label=version&color=688ED6&filter=v*" | grep -o 'v0.1.0' | head -1`
Expected: `v0.1.0` (le badge contient la version).

- [x] **Step 2: Vérifier que les assets sont accessibles publiquement** ✅ (200)

Run: `curl -s -o /dev/null -w "%{http_code}\n" "https://raw.githubusercontent.com/DjoAHP/README-templates/main/assets/docs/banner.webp"`
Expected: `200`.

- [x] **Step 3: Ouvrir la page pour contrôle visuel** ✅ (confirmé par l'utilisateur)

Run: `gh repo view DjoAHP/README-templates --web`
Expected (à l'œil) : bannière pleine largeur, titre, badge version bleu `688ED6` cliquable, bouton Windows cliquable, accroche, description, gif.

- [x] **Step 4: Ajuster si le rendu ne convient pas** ✅ (aucun ajustement nécessaire)

Cas connus et replis :
- **Bannière trop grande / mal cadrée** → remplacer `width="100%"` par `width="880"` dans `README.md` **et** `templates/LOGICIEL.md`.
- **Badge vide** → vérifier qu'une release existe (`gh release list`).
- **Gif trop lourd à charger** → garder `width="880"` ; envisager une version WebP animée plus tard.

Après tout ajustement, refaire un commit/push :
```bash
cd /mnt/c/dev/ASSETS_RELEASE_gh/Template
git add -A
git commit -m "fix: ajustement du rendu de l'en-tête"
git push
```

- [x] **Step 5: Consigner le résultat** ✅ (b90cdc6)

Ajouter une ligne datée dans `BRAINSTORM_PLAN.md` :
```markdown
## Résultat du banc d'essai (YYYY-MM-DD)
- Rendu validé sur https://github.com/DjoAHP/README-templates
- Ajustements effectués : [aucun | décrire]
```

Puis commit :
```bash
git add BRAINSTORM_PLAN.md
git commit -m "docs: consignation du résultat du banc d'essai"
git push
```

---

## Auto-relecture du plan (contre le spec)

**1. Couverture du spec :**
- §2 décisions Q1–Q10 → appliquées dans le gabarit (Task 2) et le banc d'essai (Task 4). ✅
- §3 structure → Tasks 1 (réorganisation) + 3 (git). ✅
- §4 convention assets → utilisée telle quelle (noms fixes). ✅
- §5 jetons `{{...}}` → Task 2 (gabarit) + Task 4 (instance). ✅
- §6 gabarit → Task 2. ✅
- §7 stratégie de test → Tasks 5, 6, 7. ✅
- §8 hors périmètre → aucun task ne les introduit. ✅
- §9 risques → replis prévus en Task 7. ✅

**2. Marqueurs de remplissage :** aucun `TBD`/`TODO`. Chaque step contient le contenu ou la commande réelle. ✅

**3. Cohérence des identifiants :** le nom de dépôt `README-templates` est identique dans Tasks 5, 6, 7 et `GITHUB_REPO` en Task 4. Les 6 jetons sont identiques entre §5, Task 2 et Task 4. ✅

**Écart résiduel assumé :** pas de test unitaire automatisable (projet documentaire) → remplacé par des vérifications `curl`/`grep` et un contrôle visuel (Task 7), conformément à la note méthodologique.
