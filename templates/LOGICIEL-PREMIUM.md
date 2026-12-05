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

<!-- Gif de démo (optionnel) : supprime ce bloc si tu n'as pas de démo. -->
<p align="center">
  <img src="assets/docs/demo.gif" alt="{{APP_NAME}} : {{TAGLINE}}" width="880">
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
