# Chapitre 5 — SASS / SCSS

**SASS** (*Syntactically Awesome Style Sheets*) est un **préprocesseur CSS** : il étend le langage CSS avec des fonctionnalités de programmation (variables, imbrication, modules, mixins, fonctions, boucles) pour mieux organiser et maintenir les feuilles de style.

---

## 1. Syntaxes et Compilation

Il existe deux syntaxes :
- **SCSS (`.scss`)** : la plus utilisée, sur-ensemble de CSS (accolades `{}` et points-virgules `;` conservés).
- **SASS (`.sass`)** : syntaxe indentée plus ancienne, sans accolades ni points-virgules.

### Comment relier SASS au HTML ?
Le navigateur **ne comprend que le CSS**, jamais le `.scss`.  
Workflow : **Écrire en `.scss` → Compiler (ex : extension VS Code *Live Sass Compiler* / *Watch Sass*) → Génère `.css` → Lier le `.css` dans `<link>` du HTML.**

---

## 2. Variables (`$`)

Contrairement aux variables CSS (`--var`), les variables SASS commencent par `$` et sont résolues à la compilation :

```scss
$primary-color: #3498db;
$font-color: #333;
$breakpoint-mobile: 768px;

body {
    color: $font-color;
}
```

---

## 3. Imbrication (*Nesting*) et sélecteur parent (`&`)

Permet de structurer les règles CSS comme la hiérarchie HTML :

```scss
nav {
    background-color: #222;
    ul {
        list-style: none;
        li a {
            color: white;
            &:hover { // & fait référence au sélecteur parent (nav ul li a)
                color: $primary-color;
            }
        }
    }
}
```
> **Bonne pratique :** limiter la profondeur d'imbrication (3 niveaux max) pour éviter des sélecteurs CSS générés trop lourds.

---

## 4. Fichiers partiels (`_`) et Modules (`@use`)

Pour découper le style en fichiers thématiques (`_variables.scss`, `_mixins.scss`, `_header.scss`, `_footer.scss`...) :

1. **Nommage :** un fichier partiel commence toujours par un underscore `_` (ex : `_variables.scss`). Cela indique au compilateur de **ne pas** générer de fichier `.css` séparé pour ce partiel.
2. **Importation avec `@use` :**
   - Toujours placé en **tout début de fichier**.
   - On omet le `_` et l'extension `.scss` : `@use 'variables';`.
   - Par défaut, on préfixe par le nom du module : `variables.$primary-color`.
   - Avec `as *`, on supprime le préfixe : `@use 'variables' as *;` → `$primary-color`.
   - **Règle importante :** avec `@use`, **chaque partiel doit charger lui-même** les modules dont il a besoin (`_header.scss` doit faire `@use 'variables' as *;`).

```scss
// main.scss
@use 'variables' as *;
@use 'mixins';
@use 'header';
@use 'footer';
```

---

## 5. Héritage (`%` et `@extend`)

Permet de partager un bloc de propriétés CSS sans paramètres ni valeur de retour :

```scss
%bouton-base {
    padding: 10px 20px;
    border-radius: 5px;
}

.btn-valider {
    @extend %bouton-base;
    background-color: green;
}
```

---

## 6. Mixins (`@mixin`, `@include`, `@content`)

Regroupent des déclarations CSS réutilisables, **avec paramètres** (mais sans valeur de retour) :

```scss
// Dans _mixins.scss (ne génère aucune ligne CSS tant qu'il n'est pas appelé)
@use 'variables' as *;

@mixin mobile {
    @media screen and (max-width: $breakpoint-mobile) {
        @content; // Insère le bloc passé lors de l'appel
    }
}

@mixin card($width) {
    width: $width;
    padding: 20px;
    background-color: $bg-color-v2;
    @include mobile {
        width: 100%;
    }
}
```
Appel dans un autre fichier :
```scss
.service-item {
    @include mixins.card(30%);
}
```

---

## 7. Modules intégrés, Fonctions, Boucles et Maps

### 7.1 Modules intégrés SASS
Chargés avec `@use 'sass:nom-du-module';` :
- `sass:color` : `color.adjust(...)`, `color.mix(...)`
- `sass:math` : `math.div(...)`, `math.round(...)`
- `sass:map` : `map.get(...)`

### 7.2 Fonctions (`@function` / `@return`)
Avec paramètres **et valeur de retour** (pour calculer une valeur) :
```scss
@function doubler($taille) {
    @return $taille * 2;
}
```

### 7.3 Boucles et Conditions (`@for`, `@each`, `@if` / `@else`)
Permettent de générer du CSS dynamiquement :
```scss
// Boucle @for
@for $i from 1 through 3 {
    .col-#{$i} { width: 100% / $i; }
}

// Parcours de liste avec @each
$couleurs: red, green, blue;
@each $c in $couleurs {
    .text-#{$c} { color: $c; }
}

// Condition @if / @else
@if $theme == dark {
    background: black;
} @else {
    background: white;
}
```

### 7.4 Maps (dictionnaires clé-valeur)
```scss
@use 'sass:map';

$themes: (
    "primary": #3498db,
    "danger": #e74c3c
);

.alerte {
    color: map.get($themes, "danger");
}

// Parcourir une map :
@each $nom, $couleur in $themes {
    .bg-#{$nom} { background-color: $couleur; }
}
```
