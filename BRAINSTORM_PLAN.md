# Plan de brainstorming — Templates README

> Fichier de suivi temporaire (durant le brainstorming). Sera remplacé/complété
> par le spec final dans `docs/superpowers/specs/`.

## Objectif

Créer des gabarits de README GitHub réutilisables pour les projets de l'utilisateur :

1. **Logiciels** (avec exécutables) ← *on commence ici*
2. Applications (PWA, SaaS…)
3. Sites internet

Accent sur **l'en-tête / présentation du dépôt** (bannière, titre, badges, accroche,
description, gif de démo).

## Checklist brainstorming

- [x] 1. Explorer le contexte du projet
- [x] 2. Proposer le compagnon visuel → **refusé** (tout se fait ici)
- [x] 3. Poser les questions de clarification (une à la fois)
- [x] 4. Proposer 2-3 approches (avec compromis)
- [x] 5. Présenter le design (par sections, validation à chaque étape)
- [x] 6. Écrire le doc de design dans `docs/superpowers/specs/` ✅
- [x] 7. Auto-relecture du spec ✅
- [x] 8. L'utilisateur relit le spec ✅ (validé + gif fourni)
- [x] 9. Passer à `writing-plans` ✅
      → plan : `docs/superpowers/plans/2026-12-05-readme-templates-logiciel.md`

## Contraintes / décisions connues

- Environnement de test = **ce projet devient un dépôt Git**, avec commit/push.
- Les badges dynamiques nécessitent : `package.json`, tags, releases.
- Assets locaux prévus : `assets/docs/banner.webp`, `logo.svg`, `windows.svg`
- Incohérences repérées dans `LOGICIEL_temp.md` :
  - Badge version pointe sur `DjoAHP/MyTvPlayer` (package-json)
  - Bouton Windows pointe sur `DjoAHP/ScreenCapt`
  - Bannière/logo = `MyTvPlayer`
  → 3 noms différents dans un même en-tête : à normaliser.

## Décisions prises

- **Q1 — Visibilité :** dépôt PUBLIC si l'on veut des badges dynamiques.
  (Confirmé par doc Shields.io : aucun `?token=` possible, pool = données publiques.)
- **Q2 — Source de version :** `github/v/release` (dernier tag/release), avec
  possibilité de `filter=v*`. Universel (indépendant du langage), cohérent avec
  le bouton de téléchargement `releases/latest`.

## Points techniques à trancher (questions)

- [x] Q1. Visibilité du dépôt (public/privé) et impact sur les badges dynamiques
- [x] Q2. Source de vérité de la « version » (tag/release vs package.json)
- [x] Q3. Périmètre : **en-tête seul** (le squelette de sections viendra après)
- [x] Q4. Réutilisation : **fichier modèle à copier-coller** (générateur plus tard)
- [x] Q5. Boutons plateforme : **Windows seul** pour commencer (lien `releases/latest`)
- [x] Q6. Assets : **copiés dans chaque dépôt** `assets/docs/`, **noms identiques**
      (`banner.webp`, `logo.svg`, `windows.svg`, `demo.gif`).
- [x] Q7. Visuel en-tête : **défaut `banner.webp` pleine largeur** (sans contrainte
      de taille). Logo carré `logo.svg` = remplacement manuel au besoin.
- [x] Q8. Couleur : **une seule couleur par README** (`#688ED6` par défaut,
      personnalisable à la main selon l'app).
- [x] Q9. Badges : **version (release) + bouton Windows** seulement. Licence /
      plateformes / downloads = documentés mais non inclus par défaut.
- [x] Q10. Gif démo : **optionnel** (à supprimer si absent ; emplacement prévu).

## Checklist décisions terminée → passage à la proposition de design

## Résultat du banc d'essai (2026-12-05)
- Rendu validé sur https://github.com/DjoAHP/README-templates
- Badge dynamique actif : `version: v0.1.0` (release Latest)
- Assets accessibles (HTTP 200) : banner.webp, logo.svg, windows.svg, demo.gif
- Bouton Windows → releases/latest (302, OK)
- Ajustements effectués : aucun
