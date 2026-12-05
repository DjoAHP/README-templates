<!--
  APERÇU — Techniques de README « premium » (banc d'essai)
  Ce fichier n'est PAS un gabarit : c'est une démo vivante.
  Bascule ton thème GitHub (clair/sombre) pour voir certaines techniques.
-->

# 🧪 Aperçu — README « premium »

Cette page démontre, en conditions réelles, les techniques candidates pour enrichir
le gabarit **Logiciel**. Chaque bloc est indépendant : dis-moi lesquels te plaisent.

> [!NOTE]
> **A1 — Bascule ton thème GitHub (☀️ / 🌙)** pour voir la bannière changer.
> C'est la technique « image clair/sombre ».

<div align="center">

<!-- A1 : image différente selon le thème (ici 2 images distinctes pour que le changement soit visible) -->
<img src="assets/docs/banner.webp#gh-light-mode-only" alt="Bannière (mode clair)" width="100%">
<img src="assets/docs/logo.svg#gh-dark-mode-only" alt="Logo (mode sombre)" width="200">

<h1>Nom de l'application</h1>

<!-- B1 + B3 : rangée de badges dynamiques, style « for-the-badge » -->
<p>
  <img src="https://img.shields.io/github/v/release/DjoAHP/README-templates?label=version&color=688ED6&filter=v*&style=for-the-badge" alt="Version" />
  <img src="https://img.shields.io/github/downloads/DjoAHP/README-templates/total?label=downloads&color=688ED6&style=for-the-badge" alt="Téléchargements" />
  <img src="https://img.shields.io/github/last-commit/DjoAHP/README-templates?label=last%20commit&color=688ED6&style=for-the-badge" alt="Dernier commit" />
  <img src="https://img.shields.io/github/stars/DjoAHP/README-templates?label=stars&color=688ED6&style=for-the-badge" alt="Étoiles" />
  <img src="https://img.shields.io/github/issues/DjoAHP/README-templates?label=issues&color=688ED6&style=for-the-badge" alt="Issues" />
  <img src="https://img.shields.io/github/license/DjoAHP/README-templates?label=license&color=688ED6&style=for-the-badge" alt="Licence" />
</p>

<p><strong>Phrase d'accroche de l'application (2 lignes max).</strong></p>

<!-- B2 : badges « tech stack » avec logos -->
<p>
  <img src="https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=white" alt="React">
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript">
  <img src="https://img.shields.io/badge/Tauri-24C8DB?style=flat-square&logo=tauri&logoColor=white" alt="Tauri">
  <img src="https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white" alt="Node.js">
  <img src="https://img.shields.io/badge/Windows-0078D6?style=flat-square&logo=windows&logoColor=white" alt="Windows">
</p>

<p>
  <a href="https://github.com/DjoAHP/README-templates/releases/latest">
    <img src="assets/docs/windows.svg" alt="Download for Windows" height="48">
  </a>
</p>

</div>

<!-- A2 : séparateur SVG maison (local, aucun service externe) -->
<img src="assets/docs/separator.svg" alt="" width="100%">

<p align="center">
Description complète de l'application (paragraphe de présentation).
</p>

<!-- C6 : sommaire ancré avec emojis -->
## 📑 Sommaire

- [✨ Fonctionnalités](#-fonctionnalités)
- [📦 Installation](#-installation)
- [🚀 Utilisation](#-utilisation)
- [🏗️ Architecture](#️-architecture)
- [❓ FAQ](#-faq)

<img src="assets/docs/separator.svg" alt="" width="100%">

<!-- C3 : grille de fonctionnalités (emoji + tableau) -->
## ✨ Fonctionnalités

| | Fonctionnalité | Description |
|---|---|---|
| 🎬 | **Lecture fluide** | Interface réactive, sans latence |
| 🎨 | **Thèmes** | Clair / sombre automatique |
| ⚡ | **Léger** | Démarre en moins d'une seconde |
| 🔒 | **Hors-ligne** | Aucune donnée envoyée |

<!-- C1 : alertes GitHub natives -->
## 📦 Installation

> [!IMPORTANT]
> Windows 10 ou supérieur est requis.

> [!TIP]
> Télécharge directement le dernier installeur depuis la page des releases.

> [!WARNING]
> Ferme toute instance en cours avant de mettre à jour.

> [!CAUTION]
> Ne supprime pas le dossier de données sans sauvegarde préalable.

> [!NOTE]
> Une version macOS est à l'étude.

<!-- C5 : diagramme Mermaid (natif GitHub) -->
## 🏗️ Architecture

```mermaid
flowchart LR
    UI[🖥️ Interface React] --> Core[⚙️ Moteur Tauri]
    Core --> DB[(🗄️ Base SQLite)]
    Core --> API{{☁️ API distante}}
    DB --> Cache[📦 Cache local]
```

<!-- C2 : sections repliables -->
## ❓ FAQ

<details>
<summary><strong>L'application est-elle gratuite ?</strong></summary>

Oui, entièrement gratuite et open source.

</details>

<details>
<summary><strong>Où sont stockées mes données ?</strong></summary>

En local, dans une base SQLite. Rien n'est envoyé sur un serveur.

</details>

<img src="assets/docs/separator.svg" alt="" width="100%">

<!-- D2 : service externe (à utiliser avec prudence) -->
## 📊 Statistiques (service externe)

> [!WARNING]
> Ce bloc dépend d'un service tiers (github-readme-stats). S'il tombe,
> l'image ne s'affiche plus. À réserver aux projets « vitrine ».

<p align="center">
  <img src="https://github-readme-stats.vercel.app/api/pin/?username=DjoAHP&repo=README-templates&theme=transparent" alt="Carte de stats (service externe)">
</p>

---

<p align="center"><em>Fin de l'aperçu — dis-moi les blocs A1 → D2 que tu veux garder.</em></p>
