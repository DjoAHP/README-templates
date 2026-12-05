<!--
  APERÇU — Techniques de README « premium » (banc d'essai)
  Ce fichier n'est PAS un gabarit : c'est une démo vivante.
  Bascule ton thème GitHub (clair/sombre) pour voir certaines techniques.
-->

# 🧪 Aperçu — README « premium »

Cette page démontre, en conditions réelles, les techniques candidates pour enrichir
le gabarit **Logiciel**. Chaque bloc est indépendant.

> [!NOTE]
> **A1 — Bascule ton thème GitHub (☀️ / 🌙)** pour voir la bannière changer.
> C'est la technique « image clair/sombre » : une image pour le mode clair,
> une autre pour le mode sombre.

<div align="center">

<!-- A1 : une bannière différente selon le thème -->
<img src="assets/docs/banner_light.webp#gh-light-mode-only" alt="Bannière (mode clair)" width="100%">
<img src="assets/docs/banner.webp#gh-dark-mode-only" alt="Bannière (mode sombre)" width="100%">

<h1>Nom de l'application</h1>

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

<!-- A2 : séparateur SVG maison, discret (local, aucun service externe) -->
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

<p align="center"><em>Fin de l'aperçu — A1 · A2 · B2 · C1 · C2 · C3 · C5 · C6 · D2</em></p>
