<!--
  ============================================================
  EN-TÊTE README — GABARIT « LOGICIEL »
  Remplace tous les jetons {{...}} avant publication.
  Couleur par défaut : 688ED6 (à adapter à l'application).

  ⚠ APERÇU : ce fichier est un GABARIT, pas un README.
  Les images utilisent des chemins RELATIFS À LA RACINE du projet
  (« assets/docs/... »), car le README final y sera écrit. Dans
  « templates/ », GitHub les résout en « templates/assets/docs/... » :
  elles apparaissent donc cassées, c'est NORMAL.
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
