# Template README « Logiciel PREMIUM » — Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Créer un second gabarit d'en-tête README « premium » pour les dépôts de logiciels, plus riche que le gabarit sobre, et le valider en conditions réelles.

**Architecture:** Un fichier modèle `templates/LOGICIEL-PREMIUM.md` (jetons `{{...}}`, blocs variables `{{STACK_BADGES}}` / `{{FEATURES}}`), plus une instance réelle `README-PREMIUM.md` dans le dépôt banc d'essai `DjoAHP/README-templates`. Le gabarit sobre `templates/LOGICIEL.md` reste **intact**.

**Tech Stack:** Markdown, HTML inline, Shields.io, SVG, Git + GitHub CLI (`gh`).

**Référence spec :** `docs/superpowers/specs/2026-12-05-readme-templates-logiciel-premium-design.md`

**Note méthodologique :** projet documentaire. « Tester » = observer le rendu sur GitHub (clair/sombre, alerts, tableau, badge). Chaque tâche se termine par un commit.

---

## Structure des fichiers

| Fichier | Responsabilité |
|---|---|
| `templates/LOGICIEL-PREMIUM.md` | Le gabarit premium (source de vérité). |
| `README-PREMIUM.md` | Instance réelle du gabarit, remplie pour le banc d'essai. |
| `assets/docs/separator.svg` | Séparateur (déjà présent, validé : viewBox 1200×4, trait 1.2px). |
| `README.md` | Mode d'emploi — complété en Task 4. |

---

## Task 1: Écrire le gabarit `templates/LOGICIEL-PREMIUM.md`

**Files:**
- Create: `templates/LOGICIEL-PREMIUM.md`

- [x] **Step 1: Écrire le fichier** ✅

Contenu exact (les blocs `{{STACK_BADGES}}` et `{{FEATURES}}` sont des exemples in-line à remplacer) :

```html
<!--
  ============================================================
  EN-TÊTE README — GABARIT « LOGICIEL PREMIUM »
  Variante riche. Remplace tous les jetons {{...}} avant publication.
  Couleur par défaut : 688ED6 (à adapter à l'application).
  Bannière : banner_light.webp (clair) / banner.webp (sombre).
  Séparateur : separator.svg (couleur à éditer selon l'app).
  ============================================================
-->
<div align="center">

  <!-- Bannière différente selon le thème GitHub (clair / sombre) -->
  <img src="assets/docs/banner_light.webp#gh-light-mode-only" alt="{{APP_NAME}}" width="100%">
  <img src="assets/docs/banner.webp#gh-dark-mode-only" alt="{{APP_NAME}}" width="100%">

  <h1>{{APP_NAME}}</h1>

  <!-- Badge de version unique (mène à la liste des releases) -->
  <p>
    <a href="https://github.com/{{GITHUB_USER}}/{{GITHUB_REPO}}/releases">
      <img
        src="https://img.shields.io/github/v/release/{{GITHUB_USER}}/{{GITHUB_REPO}}?label=version&color={{ACCENT_COLOR}}&filter=v*"
        alt="Version" />
    </a>
  </p>

  <p><strong>{{TAGLINE}}</strong></p>

  <!-- STACK_BADGES : 3 à 6 badges « tech stack » avec logos.
       Exemples (remplacer par la stack du projet) : -->
  <p>
    <img src="https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=white" alt="React">
    <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript">
    <img src="https://img.shields.io/badge/Windows-0078D6?style=flat-square&logo=windows&logoColor=white" alt="Windows">
  </p>

  <p>
    <a href="https://github.com/{{GITHUB_USER}}/{{GITHUB_REPO}}/releases/latest">
      <img src="assets/docs/windows.svg" alt="Download for Windows" height="48">
    </a>
  </p>

</div>

<!-- Séparateur : trait fin dégradé (affiché à height=4 pour rester fin) -->
<img src="assets/docs/separator.svg" alt="" width="100%" height="4">

<p align="center">
{{DESCRIPTION}}
</p>

<img src="assets/docs/separator.svg" alt="" width="100%" height="4">

## 📑 Sommaire

- [✨ Fonctionnalités](#-fonctionnalités)
- [📦 Installation](#-installation)

<img src="assets/docs/separator.svg" alt="" width="100%" height="4">

## ✨ Fonctionnalités

<!-- FEATURES : une ligne par fonctionnalité (emoji + nom + description) -->
| | Fonctionnalité | Description |
|---|---|---|
| 🎬 | **Lecture fluide** | Interface réactive, sans latence |
| 🎨 | **Thèmes** | Clair / sombre automatique |
| ⚡ | **Léger** | Démarre en moins d'une seconde |
| 🔒 | **Hors-ligne** | Aucune donnée envoyée |

## 📦 Installation

> [!IMPORTANT]
> Windows 10 ou supérieur est requis.

> [!TIP]
> Télécharge directement le dernier installeur depuis la page des releases.
```

- [x] **Step 2: Vérifier les 6 jetons** ✅

Run: `grep -o '{{[A-Z_]*}}' /mnt/c/dev/ASSETS_RELEASE_gh/Template/templates/LOGICIEL-PREMIUM.md | sort -u`
Expected: `{{ACCENT_COLOR}}`, `{{APP_NAME}}`, `{{DESCRIPTION}}`, `{{GITHUB_REPO}}`, `{{GITHUB_USER}}`, `{{TAGLINE}}`.

- [x] **Step 3: Vérifier l'absence des blocs rejetés** ✅

Run: `grep -nE 'for-the-badge|mermaid|github-readme-stats|<details>' /mnt/c/dev/ASSETS_RELEASE_gh/Template/templates/LOGICIEL-PREMIUM.md`
Expected: aucune sortie (exit 1).

- [x] **Step 4: Commit** ✅ (1a45707)

```bash
cd /mnt/c/dev/ASSETS_RELEASE_gh/Template
git add templates/LOGICIEL-PREMIUM.md
git commit -m "docs(template): gabarit Logiciel PREMIUM"
```

---

## Task 2: Écrire l'instance `README-PREMIUM.md` (banc d'essai)

**Files:**
- Create: `README-PREMIUM.md`

- [x] **Step 1: Construire l'instance depuis le gabarit** ✅

Valeurs : `APP_NAME` = `README Templates Premium`, `GITHUB_USER` = `DjoAHP`, `GITHUB_REPO` = `README-templates`, `ACCENT_COLOR` = `688ED6`, `TAGLINE` = `Vitrine premium : bannière clair/sombre, stack, alertes.`, `DESCRIPTION` = une phrase d'accroche du banc d'essai.

Écrire dans `/mnt/c/dev/ASSETS_RELEASE_gh/Template/README-PREMIUM.md` une version **remplie** du gabarit, identique à `templates/LOGICIEL-PREMIUM.md` mais avec tous les jetons remplacés et les exemples de `{{STACK_BADGES}}`/`{{FEATURES}}` conservés tels quels (ils servent de démo).

- [x] **Step 2: Vérifier qu'aucun jeton ne subsiste** ✅

Run: `grep -nE '\{\{[A-Z_]+\}\}' /mnt/c/dev/ASSETS_RELEASE_gh/Template/README-PREMIUM.md`
Expected: aucune sortie (exit 1).

- [x] **Step 3: Commit et push** ✅ (ef6ab90)

```bash
cd /mnt/c/dev/ASSETS_RELEASE_gh/Template
git add README-PREMIUM.md
git commit -m "docs: instance banc d'essai du gabarit premium"
git push origin main
```

---

## Task 3: Vérifier le rendu réel sur GitHub

**Files:** aucun (vérification)

- [x] **Step 1: Vérifier le badge version** ✅ (v0.1.0)

Run: `curl -s "https://img.shields.io/github/v/release/DjoAHP/README-templates?label=version&color=688ED6&filter=v*&cb=$(date +%s)" | grep -o 'v0\.1\.0' | head -1`
Expected: `v0.1.0`.

- [x] **Step 2: Vérifier les assets clair/sombre** ✅ (200/200/200)

Run:
```bash
for f in banner_light.webp banner.webp separator.svg; do
  printf "%-20s " "$f"
  curl -s -o /dev/null -w "%{http_code}\n" "https://raw.githubusercontent.com/DjoAHP/README-templates/main/assets/docs/$f"
done
```
Expected: `200` pour les trois.

- [ ] **Step 3: Contrôle visuel** (en attente de confirmation utilisateur)

Run: `gh repo view DjoAHP/README-templates --web` (ou ouvrir `https://github.com/DjoAHP/README-templates/blob/main/README-PREMIUM.md`)
À l'œil : bannière change avec le thème (clair/sombre), badge version bleu cliquable, badges tech stack, bouton Windows, séparateurs fins, sommaire, tableau de fonctionnalités, alertes `IMPORTANT` / `TIP`.

- [x] **Step 4: Ajuster si nécessaire** ✅ (aucun ajustement requis : assets et badge OK)

Cas connus :
- **Rendu inchangé après push** → cache GitHub (Camo) : ajouter `?v=N` sur les URLs d'assets.
- **Bannière clair/sombre identique** → vérifier l'ordre des fragments `#gh-light-mode-only` / `#gh-dark-mode-only`.

Après ajustement, commit/push puis revérifier.

---

## Task 4: Mettre à jour le mode d'emploi `README.md`

**Files:**
- Modify: `README.md`

- [x] **Step 1: Documenter la coexistence des deux gabarits** ✅

Dans la section « Gabarits disponibles » de `README.md`, ajouter une entrée pour le gabarit premium :

```markdown
- `templates/LOGICIEL-PREMIUM.md` — variante **riche** (bannière clair/sombre, badges tech stack, sommaire, alertes).
```

- [x] **Step 2: Compléter la section « Utilisation »** ✅

Ajouter les deux étapes spécifiques au premium :

```markdown
4. (Premium) Fournir `assets/docs/banner_light.webp` (mode clair) et `assets/docs/separator.svg`.
5. (Premium) Éditer la couleur `#688ED6` dans `separator.svg` selon l'application.
```

- [x] **Step 3: Commit et push** ✅

```bash
cd /mnt/c/dev/ASSETS_RELEASE_gh/Template
git add README.md
git commit -m "docs(readme): mode d'emploi du gabarit premium"
git push origin main
```

---

## Auto-relecture du plan (contre le spec)

**1. Couverture du spec :**
- §2 décisions (A1 ✅, A2 ✅, B2 ✅, Ver ✅, C1 ✅, C3 ✅, C6 ✅ ; B1/B3 ❌, C2/C5 ❌, D2 ❌) → Task 1 (gabarit). ✅
- §3 convention assets (`banner_light.webp`, `separator.svg`) → Tasks 1, 3. ✅
- §4 jetons + blocs variables → Tasks 1, 2. ✅
- §5 structure → Task 1. ✅
- §6 stratégie de test → Task 3. ✅
- §7 hors périmètre → Task 1 Step 3 vérifie l'absence des blocs rejetés. ✅
- §8 risques → replis prévus en Task 3 Step 4. ✅

**2. Marqueurs de remplissage :** aucun `TBD`/`TODO`. ✅

**3. Cohérence des identifiants :** `README-templates` identique partout ; les 6 jetons identiques entre spec, Task 1 et Task 2. ✅

**Écart résiduel assumé :** pas de test unitaire automatisable (projet documentaire) → vérifications `curl`/`grep` + contrôle visuel (Task 3).
