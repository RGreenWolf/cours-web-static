# Chapitres 3 & 4 — Layout (Flexbox, Grid), RWD et Animations

Ce document couvre la mise en page moderne en CSS3 (**Flexbox** et **CSS Grid**), le **Responsive Web Design (RWD)** (TP4) ainsi que les notions d'animation abordées en TP3.

---

## 1. Flexbox (Boîtes Flexibles)

Flexbox permet d'aligner et de distribuer des éléments dans **une seule dimension** (en ligne ou en colonne).  
On distingue toujours le **conteneur parent** (`display: flex`) et ses **éléments enfants** (items flexibles).

### 1.1 Propriétés du conteneur parent
```css
.conteneur {
    display: flex;
    flex-direction: row; /* row | row-reverse | column | column-reverse */
    flex-wrap: wrap;     /* nowrap (défaut) | wrap | wrap-reverse */
    justify-content: space-between; /* Alignement sur l'axe PRINCIPAL */
    align-items: center;            /* Alignement sur l'axe SECONDAIRE */
}
```

- **`flex-direction`** définit l'axe principal :
  - `row` (défaut) : horizontal de gauche à droite (`row-reverse` : droite à gauche).
  - `column` : vertical de haut en bas.
- **`justify-content`** (axe principal) : `flex-start`, `flex-end`, `center`, `space-between` (espace entre les blocs), `space-around`, `space-evenly`.
- **`align-items`** (axe secondaire, perpendiculaire) : `stretch` (défaut), `flex-start`, `flex-end`, `center`.
- **`flex-wrap: wrap`** : autorise les éléments à passer à la ligne s'il n'y a plus assez de place.

> **Astuce centrage parfait :** sur un conteneur, `display: flex; justify-content: center; align-items: center;` centre parfaitement son contenu horizontalement et verticalement.

### 1.2 Propriétés des éléments enfants
- `order: N;` : modifie l'ordre visuel d'affichage d'un élément (défaut `0`, ex : `order: 1`, `2`, `3`...).
- `align-self: flex-end;` : surcharge `align-items` pour un seul enfant (`flex-start`, `center`, `flex-end`).

---

## 2. CSS Grid (Système de Grille)

CSS Grid permet de créer des mises en page en **deux dimensions** (lignes **et** colonnes simultanément).

### 2.1 Définition de la grille (parent)
```css
.grille {
    display: grid;
    grid-template-columns: 100px 1fr 1fr; /* 3 colonnes : 100px puis 2 parts égales */
    grid-template-rows: 100px 100px 100px;
    column-gap: 10px;
    row-gap: 5px; /* ou raccourci : gap: 5px 10px; */
}
```
- L'unité **`fr`** (*fraction*) répartit l'espace restant disponible.
- Fonctions utiles : `repeat(3, 1fr)` ou `repeat(auto-fill, minmax(300px, 1fr))` (grille auto-adaptative).

### 2.2 Placement par numéros de lignes (enfants)
Les lignes de séparation d'une grille de $N$ colonnes sont numérotées de `1` à $N+1$ :
```css
.eltA {
    grid-row: 1 / 3;    /* De la ligne horizontale 1 à 3 (occupe 2 rangées) */
    grid-column: 1 / 2; /* De la ligne verticale 1 à 2 */
}
```

### 2.3 Placement par zones nommées (`grid-template-areas`)
Très lisible pour structurer une page complète (header, nav, main, asides, footer) :
```css
.conteneur {
    display: grid;
    grid-template-columns: 1fr 4fr 1fr;
    grid-template-rows: 100px min-content auto 100px;
    grid-template-areas:
        "Entete Entete Entete"
        "Aside1 Menu   Aside2"
        "Aside1 Contenu Aside2"
        "Pied   Pied   Pied";
}

header { grid-area: Entete; }
nav    { grid-area: Menu; }
main   { grid-area: Contenu; }
```

---

## 3. Responsive Web Design (RWD)

Le RWD permet à un site de s'adapter automatiquement à toutes les tailles d'écran (téléphone, tablette, ordinateur).

### 3.1 La balise `<meta name="viewport">` (obligatoire)
À placer dans `<head>` sur **toutes** les pages :
```html
<meta name="viewport" content="width=device-width, initial-scale=1.0">
```
- `width=device-width` : adapte la largeur de la page à celle de l'écran de l'appareil.
- `initial-scale=1.0` : fixe le zoom initial à 100 %.

### 3.2 Approche *Mobile First* et Media Queries (`@media`)
On écrit d'abord le CSS pour **petit écran (téléphone)** sans media query, puis on ajoute des règles pour les écrans plus grands avec `@media` :

```css
/* Style par défaut : Mobile (< 600px) */
nav ul li { width: 100%; }

/* Tablette (>= 600px) */
@media only screen and (min-width: 600px) {
    nav ul li { width: 25%; }
    .conteneur {
        grid-template-areas:
            "Entete Entete Entete"
            "Aside1 Menu   Menu"
            "Aside1 Contenu Contenu"
            "Aside1 Aside2 Aside2"
            "Pied   Pied   Pied";
    }
}

/* Ordinateur (>= 768px) — hérite aussi des règles >= 600px */
@media only screen and (min-width: 768px) {
    .conteneur {
        grid-template-areas:
            "Entete Entete Entete"
            "Aside1 Menu   Aside2"
            "Aside1 Contenu Aside2"
            "Pied   Pied   Pied";
    }
}
```
> **Astuce TP4 :** En *Mobile First*, le nombre de colonnes de la grille est déduit de l'affichage le plus large (ordinateur), et le nombre de lignes de l'affichage le moins large (téléphone).

### 3.3 Préfixes vendeurs
Certaines propriétés CSS récentes nécessitent des préfixes (`-webkit-`, `-moz-`, `-ms-`) pour les anciens navigateurs. On peut les générer automatiquement via **Autoprefixer** (`autoprefixer.github.io`).

---

## 4. Positionnement et Animations (Aperçu Chapitre 3 / TP3)

- **Positionnement CSS (`position`) :** `static` (défaut), `relative` (décalé par rapport à sa position normale), `absolute` (positionné par rapport au premier ancêtre non-static), `fixed` (fixé à la fenêtre), `sticky` (collant au défilement) + `top`/`right`/`bottom`/`left` et `z-index`.
- **Transitions & Animations CSS :** `transition: propriété durée;` (vue sur `article:hover` avec `transform: translateY(-4px)`), `@keyframes` + `animation`.
- **TP3 (`TP3/index.html`) :** démonstration d'animations avancées en JavaScript avec **Anime.js 4** (grille en perspective `transform: perspective(500px) rotateX(65deg)`, flous `filter: blur(100px)`, particules et logo animés). *(Rappel : JS est interdit pour le Projet final.)*
