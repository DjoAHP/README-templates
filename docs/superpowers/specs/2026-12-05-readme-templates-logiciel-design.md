# Design — Templates README (série « Logiciel »)

**Date :** 2026-12-05
**Statut :** validé (en attente de relecture finale)
**Portée :** gabarit d'en-tête README pour les dépôts de **logiciels** de DjoAHP.
Les gabarits « Applications » et « Sites internet » seront traités dans des specs
ultérieures, en réutilisant les principes posés ici.

---

## 1. Objectif

Produire un **gabarit de README réutilisable** pour les futurs dépôts de logiciels
GitHub, en mettant l'accent sur **l'en-tête / présentation du dépôt** : bannière,
titre, badge de version dynamique, bouton de téléchargement, phrase d'accroche,
description et démo animée (optionnelle).

Le gabarit doit être **esthétique**, **cohérent d'un projet à l'autre**, et
**quasi automatique** : on copie le fichier, on remplace quelques jetons, et le
rendu est bon sur GitHub.

---

## 2. Décisions de conception (validées)

| # | Sujet | Décision |
|---|-------|----------|
| Q1 | Visibilité du dépôt | **Public** si l'on veut des badges dynamiques. Un badge *dynamique* ne peut pas lire un dépôt privé (Shields.io = pool de jetons « public data only », pas de `?token=`). |
| Q2 | Source de la version | **`github/v/release`** (dernier tag/release), avec `filter=v*`. Universel (indépendant du langage), cohérent avec le bouton de téléchargement. |
| Q3 | Périmètre | **En-tête seul** pour cette itération. Le squelette de sections viendra plus tard. |
| Q4 | Réutilisation | **Fichier modèle à copier-coller.** Conçu pour qu'un générateur (script Node) soit trivial à ajouter plus tard. |
| Q5 | Boutons plateforme | **Windows seul** pour commencer, lien vers `releases/latest`. Architecture prête pour macOS/Linux. |
| Q6 | Assets | **Copiés dans chaque dépôt**, sous `assets/docs/`, avec des **noms de fichiers identiques** (`banner.webp`, `logo.svg`, `windows.svg`, `demo.gif`). |
| Q7 | Visuel d'en-tête | **Défaut : `banner.webp` en pleine largeur.** Logo carré `logo.svg` = remplacement manuel si souhaité. |
| Q8 | Couleur | **Une seule couleur par README** (`#688ED6` par défaut), personnalisable à la main selon l'application. |
| Q9 | Badges | **Version (release) + bouton Windows** uniquement. Licence / plateformes / téléchargements : documentés, non inclus par défaut. |
| Q10 | Gif de démo | **Optionnel.** Emplacement prévu, bloc à supprimer si absent. |

---

## 3. Structure du dépôt `Template`

```
Template/
├── README.md                    ← banc d'essai : README du projet Template (test du gabarit)
├── templates/
│   ├── LOGICIEL.md              ← gabarit « Logiciel » (en-tête seul)
│   │                               (APPLICATION.md, SITE.md : plus tard)
├── assets/
│   └── docs/
│       ├── banner.webp          ← bannière (pleine largeur) — exemple
│       ├── logo.svg             ← logo carré — remplacement manuel
│       ├── windows.svg          ← bouton « Download for Windows »
│       └── demo.gif             ← (à fournir par l'utilisateur)
├── docs/
│   └── superpowers/specs/       ← documents de conception (ce fichier)
└── BRAINSTORM_PLAN.md           ← notes de brainstorming (temporaire)
```

- L'ancien `LOGICIEL_temp.md` est **renommé/déplacé** vers `templates/LOGICIEL.md`.
- La convention `assets/docs/<nom-fixe>` devient la **règle officielle**.

---

## 4. Convention des assets

| Fichier | Rôle | Format | Obligatoire |
|---|---|---|---|
| `assets/docs/banner.webp` | Bannière d'en-tête, pleine largeur | WebP (ou PNG/JPG) | Oui (par défaut) |
| `assets/docs/logo.svg` | Logo carré (alternative à la bannière) | SVG | Non |
| `assets/docs/windows.svg` | Bouton « Download for Windows » | SVG | Oui si logiciel Windows |
| `assets/docs/demo.gif` | Démo animée de l'interface | GIF/WebP animé | Non |

**Règle :** mêmes noms de fichiers dans tous les dépôts. On remplace le *contenu*,
jamais le *nom*. Les chemins dans le README restent donc **relatifs et identiques**.

---

## 5. Syntaxe des jetons à remplacer

Les marqueurs utilisent des **doubles accolades** : `{{TOKEN}}`.

Justification :
- Impossible à confondre avec la syntaxe des liens Markdown (`[...]`).
- Facile à repérer (`Ctrl+F {{`, `grep -n '{{'`).
- **S'affiche tel quel si on l'oublie** → signal visuel « à remplir ».
- Trivial à remplacer par un futur script générateur.

### Jetons définis

| Jeton | Signification | Exemple |
|---|---|---|
| `{{APP_NAME}}` | Nom de l'application | `MyTvPlayer` |
| `{{GITHUB_USER}}` | Compte GitHub | `DjoAHP` |
| `{{GITHUB_REPO}}` | Nom du dépôt | `MyTvPlayer` |
| `{{ACCENT_COLOR}}` | Couleur d'accent (hex, sans `#`) | `688ED6` |
| `{{TAGLINE}}` | Phrase d'accroche (2 lignes max) | `Votre TV, partout, en un clic.` |
| `{{DESCRIPTION}}` | Description (6 à 8 lignes) | *(paragraphe)* |

---

## 6. Gabarit `templates/LOGICIEL.md`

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

### Détail des choix

- **Bannière** en `width="100%"` (pleine largeur). À valider au rendu réel ; repli possible
  sur une largeur fixe (ex. `880`) si le rendu n'est pas satisfaisant.
- **Badge version** : `github/v/release` + `filter=v*` (ignore les tags non-versionnés),
  **cliquable** vers la page `/releases`.
- **Bouton Windows** : lien vers `releases/latest` (le téléchargement le plus direct).
- **Cohérence des noms** : `{{GITHUB_USER}}` / `{{GITHUB_REPO}}` partout (fini le mélange
  `MyTvPlayer` / `ScreenCapt`).
- **Gif** : bloc explicitement marqué *optionnel*.

---

## 7. Stratégie de test (commit / push / rendu GitHub)

Pour tester des badges **dynamiques**, il faut un dépôt **public** avec **tag + release**.

1. Créer un dépôt GitHub **public** (nom retenu : `README-templates`) sous le compte `DjoAHP`.
2. `git init` dans `Template/`, commit initial, `git push` vers ce dépôt.
3. Publier un **tag** `v0.1.0` **et** une **Release** → le badge version devient réel.
4. Placer un **README de test** à la racine, construit depuis le gabarit et pointant
   **sur ce dépôt lui-même** (self-référence).
5. **Itérer** : modifier → `commit` → `push` → observer le rendu sur GitHub → ajuster.

*Le dépôt Template sert de banc d'essai ; aucun dépôt-logiciel réel n'est nécessaire.*

---

## 8. Hors périmètre (YAGNI)

Non inclus dans cette itération :
- Le squelette de sections sous l'en-tête (Fonctionnalités, Installation, etc.).
- Le générateur de script (`npm run new-readme`).
- Les gabarits « Applications » et « Sites internet ».
- Les boutons macOS / Linux.
- Les badges secondaires (licence, plateformes, téléchargements).
- Le dépôt d'assets centralisé.

---

## 9. Risques et pièges connus

| Risque | Mitigation |
|---|---|
| Badge vide tant qu'aucune release | Publier un tag/release dès le test (étape 7.3). |
| Rendu de `width="100%"` non concluant sur GitHub | Repli sur largeur fixe après observation. |
| Oubli d'un jeton `{{...}}` | Visible tel quel dans le rendu → corriger. |
| Assets absents dans un nouveau dépôt | Checklist « copier `assets/docs/` » dans le mode d'emploi. |
| Collision de nom de dépôt GitHub | Vérifier la disponibilité de `README-templates` à la création. |

---

## 10. Prochaines étapes

1. Relecture de ce spec par l'utilisateur.
2. Rédaction du **plan d'implémentation** (skill `writing-plans`).
3. Implémentation : déplacer le gabarit, écrire `templates/LOGICIEL.md`, créer le
   dépôt, pousser, tester le rendu.
4. Une fois « Logiciel » validé visuellement : concevoir « Applications » puis « Sites ».
