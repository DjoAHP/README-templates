<!--
  ============================================================
  GABARIT « LOGICIEL PREMIUM » — instance réelle
  Dépôt : DjoAHP/README-templates
  Couleur d'accent : 688ED6
  ============================================================
-->
<div align="center">

  <!-- Bannière différente selon le thème GitHub (clair / sombre) -->
  <img src="assets/docs/banner_light.webp#gh-light-mode-only" alt="README Templates" width="100%">
  <img src="assets/docs/banner.webp#gh-dark-mode-only" alt="README Templates" width="100%">

  <h1>README Templates</h1>

  <!-- Badge de version unique (mène à la liste des releases) -->
  <p>
    <a href="https://github.com/DjoAHP/README-templates/releases">
      <img
        src="https://img.shields.io/github/v/release/DjoAHP/README-templates?label=version&color=688ED6&filter=v*"
        alt="Version" />
    </a>
  </p>

  <p><strong>Des en-têtes README réutilisables pour mes logiciels.</strong></p>

  <!-- Badges « tech stack » avec logos -->
  <p>
    <img src="https://img.shields.io/badge/Markdown-000000?style=flat-square&logo=markdown&logoColor=white" alt="Markdown">
    <img src="https://img.shields.io/badge/SVG-FFB13B?style=flat-square&logo=svg&logoColor=white" alt="SVG">
    <img src="https://img.shields.io/badge/Shields.io-2F80ED?style=flat-square&logo=shieldsdotio&logoColor=white" alt="Shields.io">
  </p>

  <p>
    <a href="https://github.com/DjoAHP/README-templates/releases/latest">
      <img src="assets/docs/windows.svg" alt="Download for Windows" height="48">
    </a>
  </p>

</div>

<!-- Séparateur : trait fin dégradé (affiché à height=4 pour rester fin) -->
<img src="assets/docs/separator.svg" alt="" width="100%" height="4">

<p align="center">
Ce dépôt regroupe mes gabarits d'en-tête README, prêts à copier dans mes projets.
Il fait aussi office de banc d'essai : ce README est une instance réelle du
gabarit <code>templates/LOGICIEL-PREMIUM.md</code>, ce qui valide le rendu des
badges dynamiques et des images clair/sombre directement sur GitHub.
</p>

<p align="center">
  <img src="assets/docs/demo.gif" alt="README Templates : Des en-têtes README réutilisables pour mes logiciels." width="880">
</p>

<img src="assets/docs/separator.svg" alt="" width="100%" height="4">

## 📑 Sommaire

- [✨ Fonctionnalités](#-fonctionnalités)
- [📦 Installation](#-installation)
- [🧩 Gabarits disponibles](#-gabarits-disponibles)
- [🚀 Utilisation](#-utilisation)
- [🧭 Workflow dans un nouveau projet](#-workflow-dans-un-nouveau-projet)

<img src="assets/docs/separator.svg" alt="" width="100%" height="4">

## ✨ Fonctionnalités

| | Fonctionnalité | Description |
|---|---|---|
| 🧩 | **Gabarits prêts** | Sobre et premium, à copier-coller |
| 🌗 | **Bannière clair/sombre** | Une image adaptée à chaque thème |
| 🔖 | **Badge de version dynamique** | Mis à jour automatiquement via Shields.io |
| 🎛️ | **Tout configurable** | Jetons `{{...}}` et couleur d'accent |

## 📦 Installation

> [!IMPORTANT]
> Les gabarits supposent un dépôt **public** : les badges dynamiques Shields.io
> n'utilisent que des données publiques.

> [!TIP]
> Copie le gabarit et le dossier `assets/docs/` dans ton dépôt, puis remplace les
> jetons `{{...}}` par tes valeurs.

## 🧩 Gabarits disponibles

- `templates/LOGICIEL.md` — en-tête pour un dépôt de **logiciel** (avec exécutable).
- `templates/LOGICIEL-PREMIUM.md` — variante **riche** (bannière clair/sombre, badges tech stack, sommaire, alertes).
- `README-PREMIUM.md` — instance remplie du gabarit premium : sert d'**aperçu visuel** du gabarit (un gabarit en lui-même affiche ses images cassées sur GitHub, car ses chemins sont relatifs à la racine du projet).

## 🚀 Utilisation

1. Copier `templates/LOGICIEL.md` (ou `templates/LOGICIEL-PREMIUM.md`) dans le nouveau dépôt.
2. Copier le dossier `assets/docs/` à la racine (mêmes noms de fichiers).
3. Remplacer tous les jetons `{{...}}` (nom, compte, dépôt, couleur, accroche, description).
4. (Premium) Fournir `assets/docs/banner_light.webp` (mode clair) et `assets/docs/separator.svg`.
5. (Premium) Éditer la couleur `#688ED6` dans `separator.svg` selon l'application.

## 🧭 Workflow dans un nouveau projet

Dans chaque nouveau projet, copie :

```text
mon-projet/
├── assets/
│   └── docs/                     # éléments visuels (noms fixes) + copie du gabarit
│       ├── banner.webp
│       ├── banner_light.webp
│       ├── separator.svg
│       ├── windows.svg
│       ├── demo.gif
│       ├── logo.svg
│       └── LOGICIEL-PREMIUM.md   # le gabarit choisi (sobre ou premium)
├── AGENTS-PORTABLE.md            # instructions pour l'agent
└── README.md                     # généré
```

Puis demande à l'agent :

> « Réfère-toi à **LOGICIEL-PREMIUM.md** pour rédiger le README de ce projet. »

L'agent lit le gabarit dans `assets/docs/`, déduit ce qu'il peut de lui-même (nom,
dépôt via `git remote`, stack via `package.json`), **demande** ce qui est subjectif
(accroche, description, couleur d'accent), remplace les jetons `{{...}}` et rédige
le `README.md` à la racine du projet.
