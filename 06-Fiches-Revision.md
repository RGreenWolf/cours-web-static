# Fiches de Révision & Mémento

---

## 1. HTML5 — Points clés
- Structure obligatoire : `<!DOCTYPE html>`, `<html lang="fr">`, `<head>` (`<meta charset="UTF-8">`, `<meta name="viewport" ...>`, `<title>`), `<body>`.
- **Sémantique :** `<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<aside>`, `<footer>` (éviter d'abuser des `<div>`).
- **Listes imbriquées :** la sous-liste (`<ul>` ou `<ol>`) est **toujours à l'intérieur d'un `<li>`**.
- **Tableaux :** `colspan` fusionne des **colonnes** (horizontal), `rowspan` fusionne des **lignes** (vertical).
- **Chemins :** toujours **relatifs** (`images/logo.png`, `../index.html`), jamais de chemin absolu `C:\...`.

---

## 2. Calcul de spécificité CSS

On note la spécificité sous la forme `(Inline, ID, Classe/Pseudo-classe/Attribut, Élément/Pseudo-élément)` :

| Sélecteur | Inline | ID (`100`) | Classe / `:pseudo` / `[attr]` (`10`) | Élément / `::pseudo` (`1`) | Score |
| :--- | :---: | :---: | :---: | :---: | :---: |
| `*` | 0 | 0 | 0 | 0 | **0** |
| `p` | 0 | 0 | 0 | 1 | **1** |
| `div p` | 0 | 0 | 0 | 2 | **2** |
| `.menu li a:hover` | 0 | 0 | 2 | 2 | **22** |
| `#deux > h4:first-child` | 0 | 1 | 1 | 1 | **111** |
| `style="color: red"` | 1 | 0 | 0 | 0 | **1000** |

**Règles de résolution :**
1. Le score le plus élevé gagne.
2. À score égal, **la dernière règle déclarée** dans le CSS gagne.

---

## 3. Ordre des pseudo-classes de liens (LVHA)
Toujours dans cet ordre :
1. `a:link`
2. `a:visited`
3. `a:hover`
4. `a:active`

---

## 4. Combinateurs CSS à connaître par cœur
- `A B` : tout `B` à l'intérieur de `A` (descendant).
- `A > B` : `B` enfant **direct** de `A`.
- `A + B` : le **premier** frère `B` juste après `A`.
- `A ~ B` : **tous** les frères `B` après `A`.

---

## 5. Modèle de boîte & Centrage
- `box-sizing: border-box;` inclut `padding` et `border` dans `width`/`height` (évite les débordements).
- **Centrer du texte** dans un bloc : `text-align: center;`.
- **Centrer un bloc** horizontalement : `width: ...; margin: auto;` (ne fonctionne pas sur `inline`, penser à `display: block;`).
- **Centrer horizontalement + verticalement** avec Flexbox : `display: flex; justify-content: center; align-items: center;`.

---

## 6. Flexbox vs Grid (Cheat-sheet)

| Besoin | Flexbox (`display: flex`) | CSS Grid (`display: grid`) |
| :--- | :--- | :--- |
| Dimension | **1D** (ligne ou colonne) | **2D** (lignes + colonnes) |
| Axe principal | `flex-direction`, `justify-content` | `grid-template-columns`, `grid-template-rows` |
| Axe secondaire | `align-items`, `align-self` | `gap`, `row-gap`, `column-gap` |
| Placement enfant | `order`, `flex-wrap: wrap` | `grid-row`, `grid-column`, `grid-area` |

---

## 7. SASS — Résumé syntaxique
- Variable : `$couleur: #3498db;`
- Imbrication + parent : `a { &:hover { ... } }`
- Partiel : fichier `_nom.scss`, importé via `@use 'nom';` (ou `@use 'nom' as *;` pour éviter le préfixe `nom.`).
- Héritage : `%base { ... }` puis `@extend %base;` (sans paramètres).
- Mixin : `@mixin nom($p) { ... @content; }` puis `@include nom(val) { ... }` (avec paramètres, sans retour).
- Fonction : `@function f($x) { @return $x * 2; }` (avec paramètres et retour).
- Boucles/conditions : `@for`, `@each`, `@if` / `@else`, `map.get($map, "clé")`.

---

## 8. Bootstrap 5 — Résumé rapide
- Grille : `container` > `row` (`g-*`) > `col-12 col-md-6 col-lg-4` (12 colonnes, *Mobile First*).
- Espacements : `{m|p}{t|b|s|e|x|y}-{0..5}` (ex : `mb-4`, `py-5`, `ms-auto`).
- Couleurs : `primary`, `secondary`, `success`, `danger`, `warning`, `info`, `light`, `dark` (`bg-*`, `text-*`, `text-bg-*`, `btn-*`).
- Surcharge : charger `style.css` **après** Bootstrap et redéfinir les variables `--bs-*` ou cibler des classes dédiées.
