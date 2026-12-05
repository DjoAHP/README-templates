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
- `templates/LOGICIEL-PREMIUM.md` — variante **riche** (bannière clair/sombre, badges tech stack, sommaire, alertes).
- `README-PREMIUM.md` — instance remplie du gabarit premium, servant de banc d'essai.

## Utilisation

1. Copier `templates/LOGICIEL.md` dans le nouveau dépôt.
2. Copier le dossier `assets/docs/` à la racine (mêmes noms de fichiers).
3. Remplacer tous les jetons `{{...}}` (nom, compte, dépôt, couleur, accroche, description).
4. (Premium) Fournir `assets/docs/banner_light.webp` (mode clair) et `assets/docs/separator.svg`.
5. (Premium) Éditer la couleur `#688ED6` dans `separator.svg` selon l'application.
