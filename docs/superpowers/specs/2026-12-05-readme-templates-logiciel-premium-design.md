# Design — Template README « Logiciel PREMIUM » (enrichissement de l'en-tête)

**Date :** 2026-12-05
**Statut :** validé (en attente de relecture finale)
**Portée :** second gabarit d'en-tête README pour les dépôts de **logiciels** de DjoAHP.
Complète — sans remplacer — le gabarit sobre `templates/LOGICIEL.md`.
Les gabarits « Applications » et « Sites internet » restent hors périmètre.

---

## 1. Objectif

Proposer une variante **plus riche et stylisée** de l'en-tête Logiciel, à côté du
gabarit sobre existant. L'utilisateur choisit selon le projet :

- `templates/LOGICIEL.md` → sobre (existant, inchangé).
- `templates/LOGICIEL-PREMIUM.md` → riche (nouveau, ce spec).

Toutes les techniques retenues sont **vérifiées** : natives GitHub
(image clair/sombre, alerts) ou Shields.io. Aucune n'est interdite par
l'assainissement HTML de GitHub.

---

## 2. Décisions validées (sélection de blocs)

| Bloc | Technique | Décision |
|---|---|---|
| **A1** | Bannière **clair/sombre** (`#gh-light-mode-only` / `#gh-dark-mode-only`) | ✅ Retenu — **validé visuellement** par l'utilisateur |
| **A2** | Séparateur SVG **trait fin** dégradé, estompé aux extrémités | ✅ Retenu (validé visuellement : viewBox 1200×4, trait 1.2px, affiché `height="4"`) |
| **B1/B3** | Rangée de badges + style `for-the-badge` | ❌ Rejeté (« ne sert à rien ») |
| **B2** | Badges **tech stack** avec logos (`?logo=…`) | ✅ Retenu |
| **Ver.** | **Un seul** badge de version (style normal) | ✅ Retenu (décision (a)) |
| **C1** | **Alerts** GitHub (`[!NOTE]`, `[!TIP]`, `[!IMPORTANT]`, `[!WARNING]`, `[!CAUTION]`) | ✅ Retenu |
| **C2** | Sections **repliables** `<details>` (FAQ) | ❌ Retiré (trop chargé) |
| **C3** | **Grille de fonctionnalités** (emoji + tableau) | ✅ Retenu |
| **C5** | Diagramme **Mermaid** (architecture) | ❌ Retiré (trop chargé) |
| **C6** | **Sommaire** ancré avec emojis | ✅ Retenu |
| **D2** | Statistiques via **service externe** | ❌ Retiré (fragile) |

**Couleur du séparateur :** option **(b)** — `#688ED6` par défaut, **édité à la main**
dans `separator.svg` selon l'application.

---

## 3. Convention d'assets (mise à jour)

| Fichier | Rôle | Changement |
|---|---|---|
| `assets/docs/banner_light.webp` | Bannière **mode clair** | **Nouveau** |
| `assets/docs/banner.webp` | Bannière **mode sombre** | Rôle précisé |
| `assets/docs/separator.svg` | Trait fin dégradé | **Nouveau** |
| `assets/docs/windows.svg` | Bouton « Download for Windows » | Inchangé |
| `assets/docs/logo.svg` | Logo carré (alternative) | Inchangé |
| `assets/docs/demo.gif` | Démo animée | Inchangé |

Les chemins restent **relatifs** et identiques d'un dépôt à l'autre.

---

## 4. Jetons

Réutilisés depuis le gabarit sobre :

`{{APP_NAME}}`, `{{GITHUB_USER}}`, `{{GITHUB_REPO}}`, `{{ACCENT_COLOR}}`,
`{{TAGLINE}}`, `{{DESCRIPTION}}`

Blocs **variables** (composés projet par projet, avec exemples commentés in-line) :

- `{{STACK_BADGES}}` — 3 à 6 badges tech stack (`?logo=…`).
- `{{FEATURES}}` — lignes du tableau de fonctionnalités.

---

## 5. Structure du gabarit

```
<div align="center">
  1. Bannière clair/sombre
  2. <h1>{{APP_NAME}}</h1>
  3. Badge version unique (→ /releases)
  4. Accroche {{TAGLINE}}
  5. Badges tech stack ({{STACK_BADGES}})
  6. Bouton Windows (→ /releases/latest)
</div>
7. Séparateur
8. Description {{DESCRIPTION}}
9. Gif de démo (optionnel)
10. C6 — Sommaire (ancres emoji)
11. Séparateur
12. C3 — Fonctionnalités ({{FEATURES}})
13. C1 — Installation (alerts)
```

Fin du gabarit après la section Installation (pas d'Architecture ni de FAQ).

---

## 6. Stratégie de test

Même méthode que pour le gabarit sobre : une **instance réelle** dans le dépôt
banc d'essai (`README-PREMIUM.md`), lue sur GitHub, avec :
- bascule clair/sombre pour valider A1 ;
- contrôle que les alerts et le tableau de fonctionnalités s'affichent ;
- vérification que le badge version pointe sur la release réelle (`v0.1.0`).

---

## 7. Hors périmètre (YAGNI)

- Ne **remplace pas** `templates/LOGICIEL.md` (cohabitation).
- Pas de gabarits Applications / Sites.
- Pas de services externes (stats).
- Pas de badges `for-the-badge`, pas de rangée multi-badges.

---

## 8. Risques et pièges

| Risque | Mitigation |
|---|---|
| Bannière clair/sombre invisible si GitHub ne gère pas les fragments | Validé visuellement par l'utilisateur ; repli = une seule bannière |
| Ordre `#gh-light-mode-only` inversé | Convention : light = mode clair, dark = mode sombre |
| Séparateur trop épais | Trait réglable via la hauteur ; validé visuellement (trait 1.2px, `height="4"`) |
| Cache d'image GitHub (Camo) affiche une ancienne version | Ajouter un suffixe `?v=N` sur l'URL pour forcer le rechargement |
| Séparateur en `#688ED6` figé | Documenté : à éditer dans `separator.svg` |
| Jeton `{{...}}` oublié | Visible tel quel au rendu ; vérifié par grep |

---

## 9. Prochaines étapes

1. Relecture de ce spec par l'utilisateur.
2. Plan d'implémentation (skill `writing-plans`).
3. Écriture de `templates/LOGICIEL-PREMIUM.md` + `README-PREMIUM.md` (banc d'essai).
4. Test et validation du rendu sur GitHub.
5. Mise à jour du mode d'emploi du `README.md`.
