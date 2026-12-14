# Entraînement DS — Technologies du Web (Web Statique)

**Structure de l'épreuve :**
1. **Exercice 1 :** Gros QCM (20 questions sur tout le programme)
2. **Exercice 2 :** Positionnement CSS (`position`, `z-index`, code à trous & écriture d'après rendu visuel)
3. **Exercice 3 :** CSS Grid n°1 (création de grille et placement par lignes)
4. **Exercice 4 :** CSS Grid n°2 (`grid-template-areas` et Responsive Web Design)
5. **Exercice 5 :** Flexbox (alignement, `order`, `flex-wrap`, `align-self`)

> Le **corrigé détaillé** se trouve en bas de ce fichier. Essaie de tout faire sans regarder avant de vérifier !

---

## Exercice 1 — Gros QCM (20 questions)

*Pour chaque question, choisis la (ou les) bonne(s) réponse(s).*

**Q1. Quelle balise HTML5 permet d'intégrer une sous-liste correctement dans une liste ?**
- A) `<ul><ul>...</ul></ul>`
- B) `<ul><li>...<ul>...</ul></li></ul>`
- C) `<ul><li>...</li><ul>...</ul></ul>`
- D) `<ol><dl>...</dl></ol>`

**Q2. Dans un tableau HTML, quel attribut permet de fusionner 3 cellules horizontalement (sur une même ligne) ?**
- A) `rowspan="3"`
- B) `colspan="3"`
- C) `merge="3"`
- D) `span="3"`

**Q3. Quelle balise sémantique HTML5 représente un contenu autonome qui se suffit à lui-même (ex : un article de blog, une fiche livre) ?**
- A) `<section>`
- B) `<div>`
- C) `<article>`
- D) `<aside>`

**Q4. Quel chemin d'image est une mauvaise pratique à proscrire dans un site web ?**
- A) `images/logo.png`
- B) `../images/logo.png`
- C) `./img/logo.png`
- D) `C:\Users\Nathan\Desktop\site\images\logo.png`

**Q5. Quelle est la spécificité CSS du sélecteur `#menu ul li.active a:hover` ?**
- A) `(0, 1, 2, 3)` → 123
- B) `(0, 1, 1, 4)` → 114
- C) `(0, 2, 1, 3)` → 213
- D) `(1, 1, 2, 3)` → 1123

**Q6. Dans quel ordre obligatoire doivent être déclarées les pseudo-classes d'un lien `<a>` ?**
- A) `:hover`, `:active`, `:link`, `:visited`
- B) `:link`, `:visited`, `:active`, `:hover`
- C) `:link`, `:visited`, `:hover`, `:active`
- D) `:visited`, `:link`, `:hover`, `:active`

**Q7. Que cible le sélecteur CSS `div + p` ?**
- A) Tous les `<p>` à l'intérieur d'un `<div>`.
- B) Tous les `<p>` qui suivent un `<div>` (même parent).
- C) Uniquement le premier `<p>` qui suit immédiatement un `<div>` (même parent).
- D) Uniquement les `<p>` enfants directs d'un `<div>`.

**Q8. Que cible le sélecteur `[class*="card"]` ?**
- A) Les éléments dont la classe est exactement `card`.
- B) Les éléments dont l'attribut `class` contient la chaîne `"card"`.
- C) Les éléments dont la classe commence par `card`.
- D) Tous les enfants de `.card`.

**Q9. À quoi sert `box-sizing: border-box;` ?**
- A) À ajouter automatiquement une bordure autour de chaque boîte.
- B) À centrer la boîte horizontalement.
- C) À inclure `padding` et `border` dans le calcul de `width` et `height`.
- D) À transformer un élément `inline` en `block`.

**Q10. Pourquoi `width: 200px; margin: auto;` ne centre-t-il pas une balise `<span>` ou `<a>` par défaut ?**
- A) Parce que `margin: auto` ne fonctionne qu'avec Flexbox.
- B) Parce que ces balises sont de type `inline` par défaut (il faut `display: block`).
- C) Parce qu'il faut utiliser `text-align: center` sur la balise `<a>` elle-même.
- D) Parce que `width` doit être en `%`.

**Q11. Quelle balise `<meta>` est indispensable dans `<head>` pour que les `@media` queries fonctionnent correctement sur mobile ?**
- A) `<meta charset="UTF-8">`
- B) `<meta name="robots" content="index, follow">`
- C) `<meta name="viewport" content="width=device-width, initial-scale=1.0">`
- D) `<meta name="mobile" content="responsive">`

**Q12. En approche *Mobile First*, comment écrit-on les media queries ?**
- A) On écrit le style ordinateur par défaut, puis `@media (max-width: ...)`.
- B) On écrit le style mobile par défaut, puis `@media (min-width: ...)` pour tablette et ordinateur.
- C) On écrit uniquement `@media (width: 375px)`.
- D) On met tout le CSS dans `@media screen`.

**Q13. Que fait `justify-content: space-between;` dans un conteneur `display: flex; flex-direction: row;` ?**
- A) Centre tous les éléments verticalement.
- B) Place le premier élément au début, le dernier à la fin, et répartit l'espace restant entre eux.
- C) Passe les éléments à la ligne.
- D) Inverse l'ordre des éléments.

**Q14. En CSS Grid, que signifie `grid-template-columns: 150px 1fr 2fr;` ?**
- A) 3 colonnes de 150px chacune.
- B) 1 colonne fixe de 150px, puis l'espace restant divisé en 3 parts (1/3 et 2/3).
- C) 3 lignes de hauteurs différentes.
- D) Une grille responsive automatique.

**Q15. Quel fichier HTML doit-on lier dans `<link rel="stylesheet" href="...">` lorsqu'on utilise SASS ?**
- A) `main.scss`
- B) `_variables.scss`
- C) `main.css` (généré par compilation)
- D) `main.sass`

**Q16. En SASS, à quoi sert le préfixe `_` dans `_header.scss` ?**
- A) À rendre le fichier privé pour le navigateur.
- B) À indiquer que c'est un fichier partiel qui ne doit pas être compilé seul en `.css`.
- C) À déclarer une variable globale.
- D) À activer l'héritage `@extend`.

**Q17. Quelle est la différence entre `@mixin` et `@function` en SASS ?**
- A) `@mixin` retourne une valeur avec `@return`, `@function` génère des règles CSS.
- B) `@mixin` regroupe des déclarations CSS réutilisables (appelé avec `@include`), `@function` calcule et retourne une valeur avec `@return`.
- C) Il n'y a aucune différence.
- D) `@function` ne peut pas prendre de paramètres.

**Q18. Dans un fichier SASS utilisant `@use`, que permet `as *` (ex : `@use 'variables' as *;`) ?**
- A) D'importer tous les fichiers du dossier.
- B) D'utiliser les variables/mixins du module sans préfixer par `variables.`.
- C) De compiler plus rapidement.
- D) De supprimer les commentaires.

**Q19. En Bootstrap 5, que fait `<div class="col-12 col-md-6 col-lg-4">` dans une `.row` ?**
- A) 12 colonnes sur mobile, 6 sur tablette (`>= 768px`), 4 sur grand écran (`>= 992px`).
- B) Toujours 4 colonnes sur tous les écrans.
- C) 12 blocs par ligne sur mobile.
- D) Cache l'élément sur mobile.

**Q20. Comment personnaliser la couleur d'un bouton `.btn-primary` en Bootstrap 5 sans modifier le fichier de Bootstrap ?**
- A) Éditer directement le fichier CDN.
- B) Charger `style.css` **avant** Bootstrap et utiliser `!important`.
- C) Charger `style.css` **après** Bootstrap et redéfinir les variables `--bs-btn-*` dans `.btn-primary`.
- D) Supprimer la classe `btn`.

---

## Exercice 2 — Positionnement CSS (`position`, `z-index`)

### Partie A : Code à trous

On veut afficher une carte produit contenant une image et un badge `"PROMO"` fixé **dans le coin supérieur droit de la carte** (à `10px` du haut et `10px` de la droite), ainsi qu'un bouton `"Haut de page"` toujours visible **en bas à droite de l'écran** (`20px` du bas et `20px` de la droite), même quand on scrolle.

```html
<div class="carte">
    <span class="badge">PROMO</span>
    <img src="produit.jpg" alt="Produit">
    <h3>Casque Audio</h3>
</div>
<a href="#" class="btn-top">↑ Haut</a>
```

Complète les trous `___(1)___` à `___(7)___` :

```css
.carte {
    position: ___(1)___;
    width: 300px;
    border: 1px solid #ccc;
}

.badge {
    position: ___(2)___;
    ___(3)___: 10px;
    ___(4)___: 10px;
    background-color: red;
    color: white;
    padding: 4px 8px;
}

.btn-top {
    position: ___(5)___;
    bottom: 20px;
    right: 20px;
    ___(6)___: ___(7)___; /* Pour être sûr qu'il passe au-dessus du reste */
}
```

### Partie B : Résultat visuel → Écrire le CSS

On considère le HTML suivant :
```html
<div class="scene">
    <div class="boite b1">1</div>
    <div class="boite b2">2</div>
    <div class="boite b3">3</div>
</div>
```

On souhaite obtenir le rendu visuel suivant dans `.scene` (`400px × 300px`, bordure noire) :
```text
+---------------------------------------+
|                                       |
|   +--------+                          |
|   |   1    |                          |
|   |    +--------+                     |
|   +----|   2    |                     |
|        |        |                     |
|        +--------+                     |
|                              +------+ |
|                              |  3   | |
|                              +------+ |
+---------------------------------------+
```
Contraintes :
- Toutes les `.boite` font `80px × 80px`.
- `.b1` est placée à `30px` du haut et `30px` de la gauche de `.scene`.
- `.b2` chevauche `.b1` (placée à `60px` du haut et `70px` de la gauche de `.scene`) et doit passer **au-dessus** de `.b1`.
- `.b3` est collée en bas à droite de `.scene` (`10px` du bas, `10px` de la droite).

Écris le code CSS complet de `.scene`, `.boite`, `.b1`, `.b2` et `.b3`.

---

## Exercice 3 — CSS Grid n°1 (Placement par lignes)

On dispose du HTML suivant :
```html
<div id="grille1">
    <div class="elt eltA">A</div>
    <div class="elt eltB">B</div>
    <div class="elt eltC">C</div>
    <div class="elt eltD">D</div>
    <div class="elt eltE">E</div>
</div>
```

On souhaite obtenir exactement la disposition ci-dessous :
- **3 colonnes** : la 1ère fait `120px`, les 2 suivantes se partagent équitablement l'espace restant.
- **3 lignes** de `100px` chacune.
- Espace entre les colonnes : `10px` ; espace entre les lignes : `5px`.

```text
      120px          1fr            1fr
   +----------+---------------+---------------+
   |          |                               | 100px
   |          |               C               |
   |    A     +---------------+---------------+
   |          |       E       |       D       | 100px
   +----------+---------------+---------------+
   |                                          | 100px
   |                    B                     |
   +------------------------------------------+
```

Écris le code CSS complet pour `#grille1` et pour `.eltA`, `.eltB`, `.eltC`, `.eltD`, `.eltE`.

---

## Exercice 4 — CSS Grid n°2 (`grid-template-areas` & RWD)

On reprend une structure de page classique :
```html
<div class="conteneur">
    <header>En-tête</header>
    <nav>Menu</nav>
    <main>Contenu principal</main>
    <aside class="aside1">Aside 1</aside>
    <aside class="aside2">Aside 2</aside>
    <footer>Pied de page</footer>
</div>
```

Écris le CSS complet en **Mobile First** pour obtenir :
1. **Téléphone (par défaut, `< 600px`)** : une seule colonne visuelle (tous les blocs empilés dans l'ordre : `Entete`, `Menu`, `Contenu`, `Aside1`, `Aside2`, `Pied`).
2. **Tablette (`>= 600px`)** : 3 colonnes (`1fr 4fr 1fr`) :
   - Ligne 1 : `Entete` sur toute la largeur
   - Ligne 2 : `Aside1` à gauche (1 col), `Menu` à droite (2 cols)
   - Ligne 3 : `Aside1` à gauche (1 col), `Contenu` à droite (2 cols)
   - Ligne 4 : `Aside1` à gauche (1 col), `Aside2` à droite (2 cols)
   - Ligne 5 : `Pied` sur toute la largeur
3. **Ordinateur (`>= 768px`)** :
   - Ligne 1 : `Entete` sur toute la largeur
   - Ligne 2 : `Aside1` | `Menu` | `Aside2`
   - Ligne 3 : `Aside1` | `Contenu` | `Aside2`
   - Ligne 4 : `Pied` sur toute la largeur

*(Pense à bien lier chaque balise à sa `grid-area` !)*

---

## Exercice 5 — Flexbox

On considère le HTML suivant :
```html
<header class="topbar">
    <div class="logo">MonSite</div>
    <ul class="menu">
        <li><a href="#">Accueil</a></li>
        <li><a href="#">Projets</a></li>
        <li><a href="#">Contact</a></li>
    </ul>
</header>

<div class="flex-boites">
    <div class="item i1">1</div>
    <div class="item i2">2</div>
    <div class="item i3">3</div>
    <div class="item i4">4</div>
</div>
```

Écris le CSS pour :
1. **`.topbar`** : aligner `.logo` tout à gauche et `.menu` tout à droite, centrés verticalement. Les `<li>` de `.menu` doivent être côte à côte avec `20px` d'écart (`gap`) et sans puces.
2. **`.flex-boites`** (`height: 200px; border: 2px solid black;`) :
   - Disposer les 4 `.item` (`50px × 50px`) en ligne, centrés horizontalement, avec retour à la ligne autorisé (`wrap`).
   - Changer l'ordre visuel pour afficher : **`3 - 1 - 4 - 2`**.
   - Aligner `.i1` au centre vertical (`center`), et `.i4` tout en bas (`flex-end`).
   - Centrer le chiffre à l'intérieur de chaque `.item` horizontalement et verticalement.

---
---

# Corrigé Détaillé

## Corrigé Exercice 1 (QCM)
1. **B** — Une sous-liste doit toujours être à l'intérieur d'un `<li>`.
2. **B** — `colspan="3"` fusionne 3 colonnes horizontalement (`rowspan` = vertical).
3. **C** — `<article>` représente un contenu autonome.
4. **D** — Jamais de chemin absolu local (`C:\...`), toujours des chemins relatifs.
5. **A** — `#menu` (1 ID) + `.active` et `:hover` (2 classes/pseudo-classes) + `ul`, `li`, `a` (3 éléments) = `(0, 1, 2, 3)` = 123.
6. **C** — Ordre **LVHA** : `:link`, `:visited`, `:hover`, `:active`.
7. **C** — `+` cible uniquement le premier frère adjacent immédiat (`~` cible tous les frères suivants).
8. **B** — `*=` signifie « contient la sous-chaîne ».
9. **C** — `border-box` inclut `padding` et `border` dans `width`/`height`.
10. **B** — `<span>` et `<a>` sont `inline` par défaut : `width` et `margin: auto` sont ignorés sans `display: block`.
11. **C** — `<meta name="viewport" content="width=device-width, initial-scale=1.0">`.
12. **B** — Mobile par défaut, puis `@media (min-width: ...)` en augmentant la largeur.
13. **B** — `space-between` colle le premier au début, le dernier à la fin, et espace régulièrement entre eux.
14. **B** — `150px` fixe + `1fr` (1/3 du reste) + `2fr` (2/3 du reste).
15. **C** — Le navigateur ne lit que du CSS (`main.css`), jamais du `.scss`.
16. **B** — `_` indique un fichier partiel non compilé seul.
17. **B** — `@mixin` = bloc CSS (`@include`), `@function` = calcul avec `@return`.
18. **B** — `as *` évite d'écrire `variables.$nom`.
19. **A** — 12/12 (pleine largeur) sur mobile, 6/12 (moitié) dès `md` (`768px`), 4/12 (tiers) dès `lg` (`992px`).
20. **C** — Toujours charger `style.css` **après** Bootstrap et redéfinir les variables `--bs-btn-*`.

---

## Corrigé Exercice 2 (Positionnement)

### Partie A : Code à trous
- `(1)` `relative` (référent pour `.badge`)
- `(2)` `absolute`
- `(3)` `top`
- `(4)` `right`
- `(5)` `fixed` (fixé à la fenêtre lors du scroll)
- `(6)` `z-index`
- `(7)` `100` (ou toute valeur positive comme `10`, `999`)

### Partie B : Résultat visuel → CSS
```css
.scene {
    position: relative;
    width: 400px;
    height: 300px;
    border: 2px solid black;
}

.boite {
    position: absolute;
    width: 80px;
    height: 80px;
}

.b1 {
    top: 30px;
    left: 30px;
    z-index: 1;
}

.b2 {
    top: 60px;
    left: 70px;
    z-index: 2; /* Passe au-dessus de .b1 */
}

.b3 {
    bottom: 10px;
    right: 10px;
}
```

---

## Corrigé Exercice 3 (CSS Grid n°1)

```css
#grille1 {
    display: grid;
    grid-template-columns: 120px 1fr 1fr;
    grid-template-rows: 100px 100px 100px;
    column-gap: 10px;
    row-gap: 5px;
}

.eltA { grid-row: 1 / 3; grid-column: 1 / 2; }
.eltB { grid-row: 3 / 4; grid-column: 1 / 4; }
.eltC { grid-row: 1 / 2; grid-column: 2 / 4; }
.eltD { grid-row: 2 / 3; grid-column: 3 / 4; }
.eltE { grid-row: 2 / 3; grid-column: 2 / 3; }
```

---

## Corrigé Exercice 4 (CSS Grid n°2 + RWD)

```css
/* Mobile First (< 600px) */
.conteneur {
    display: grid;
    grid-template-columns: 1fr 4fr 1fr;
    grid-template-rows: 100px min-content auto auto auto 100px;
    grid-template-areas:
        "Entete  Entete  Entete"
        "Menu    Menu    Menu"
        "Contenu Contenu Contenu"
        "Aside1  Aside1  Aside1"
        "Aside2  Aside2  Aside2"
        "Pied    Pied    Pied";
}

header  { grid-area: Entete; }
nav     { grid-area: Menu; }
main    { grid-area: Contenu; }
.aside1 { grid-area: Aside1; }
.aside2 { grid-area: Aside2; }
footer  { grid-area: Pied; }

/* Tablette (>= 600px) */
@media only screen and (min-width: 600px) {
    .conteneur {
        grid-template-rows: 100px min-content auto auto 100px;
        grid-template-areas:
            "Entete Entete  Entete"
            "Aside1 Menu    Menu"
            "Aside1 Contenu Contenu"
            "Aside1 Aside2  Aside2"
            "Pied   Pied    Pied";
    }
}

/* Ordinateur (>= 768px) */
@media only screen and (min-width: 768px) {
    .conteneur {
        grid-template-rows: 100px min-content auto 100px;
        grid-template-areas:
            "Entete Entete  Entete"
            "Aside1 Menu    Aside2"
            "Aside1 Contenu Aside2"
            "Pied   Pied    Pied";
    }
}
```

---

## Corrigé Exercice 5 (Flexbox)

```css
/* 1. Barre de navigation */
.topbar {
    display: flex;
    justify-content: space-between;
    align-items: center;
}

.menu {
    list-style: none;
    display: flex;
    gap: 20px;
    margin: 0;
    padding: 0;
}

/* 2. Boîtes flexibles */
.flex-boites {
    height: 200px;
    border: 2px solid black;
    display: flex;
    flex-wrap: wrap;
    justify-content: center;
}

.item {
    width: 50px;
    height: 50px;
    display: flex;
    justify-content: center;
    align-items: center;
}

/* Ordre souhaité : 3 - 1 - 4 - 2 */
.i3 { order: 1; }
.i1 { order: 2; align-self: center; }
.i4 { order: 3; align-self: flex-end; }
.i2 { order: 4; }
```
