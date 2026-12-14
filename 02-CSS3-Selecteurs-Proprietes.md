# Chapitre 2 — CSS3 : Sélecteurs et Propriétés

**CSS** (*Cascading Style Sheets* = feuilles de style en cascade) définit l'aspect visuel d'une page HTML (polices, couleurs, bordures, mise en page).

---

## 1. Syntaxe et méthodes d'inclusion

```css
/* Commentaire CSS */
sélecteur {
    propriété1: valeur1;
    propriété2: valeur2;
}
```

Trois façons d'appliquer du CSS :
1. **Feuille de style externe (recommandée)** : fichier `.css` relié dans `<head>` via `<link rel="stylesheet" href="css/style.css">` → sépare parfaitement le fond et la forme.
2. **Style interne** : balise `<style>...</style>` dans `<head>`.
3. **Style en ligne (inline)** : attribut `style="..."` directement sur une balise HTML (à éviter).

---

## 2. Les sélecteurs CSS

### 2.1 Sélecteurs de base
| Sélecteur | Exemple | Cible |
| :--- | :--- | :--- |
| Universel | `* { ... }` | Toutes les balises de la page. |
| Type (balise) | `p { ... }` | Toutes les balises `<p>`. |
| Identifiant | `#titre { ... }` | L'unique élément ayant `id="titre"` (1 seule fois par page). |
| Classe | `.carte { ... }` | Tous les éléments ayant `class="carte"` (réutilisable). |
| Groupement | `h1, h2, .intro { ... }` | Plusieurs sélecteurs partageant les mêmes règles. |

### 2.2 Sélecteurs d'attributs
- `[attribut]` : possède l'attribut (ex : `input[required]`).
- `[attribut="valeur"]` : valeur exacte (ex : `input[type="text"]`).
- `[attribut*="valeur"]` : la valeur **contient** la sous-chaîne (ex : `[class*="test"]`).

### 2.3 Pseudo-éléments (`::`)
Ciblent une partie abstraite ou générée d'un élément :
- `::first-letter` : première lettre d'un bloc de texte.
- `::first-line` : première ligne d'un bloc de texte.
- `::selection` : texte surligné par l'utilisateur.
- `::before` / `::after` : insèrent du contenu au début ou à la fin d'un élément (avec la propriété `content: "..."`).

### 2.4 Pseudo-classes (`:`)
Ciblent un élément selon son **état** ou sa **position** :
- `:hover` : au survol de la souris.
- `:focus` : lorsqu'un champ de formulaire a le focus.
- `:active` : au moment du clic (entre appui et relâchement).
- `:first-child` : si l'élément est le premier enfant de son parent.
- **Spécifiques aux liens `<a>`** : `:link` (non visité), `:visited` (déjà visité).

> **Ordre obligatoire pour les liens (LVHA — *LoVe HAte*) :**  
> `:link` → `:visited` → `:hover` → `:active`  
> `:hover` **doit** venir après `:link` et `:visited`, et `:active` **doit** venir après `:hover`.

### 2.5 Sélecteurs complexes (combinateurs)
| Syntaxe | Nom | Signification |
| :--- | :--- | :--- |
| `A B` | Descendant | Tout `B` situé à l'intérieur de `A` (à n'importe quel niveau). |
| `A > B` | Enfant direct | Uniquement les `B` enfants **directs** de `A`. |
| `A + B` | Adjacent direct | Le **premier** frère `B` qui suit immédiatement `A`. |
| `A ~ B` | Frères suivants | **Tous** les frères `B` qui suivent `A` (même parent). |

---

## 3. Héritage, Cascade et Spécificité

- **Héritage :** certaines propriétés (comme `color`, `font-family`) sont transmises des parents aux enfants. On peut forcer l'héritage avec la valeur `inherit`.
- **Cascade :** en cas d'égalité de spécificité, **la dernière règle lue gagne** (d'où l'importance de l'ordre des `<link>` dans `<head>`).
- **Spécificité (poids des sélecteurs) :** en cas de conflit, la règle la plus spécifique l'emporte.

| Niveau | Poids | Exemple |
| :--- | :--- | :--- |
| 1. Style en ligne (`style="..."`) | **1000** | `<p style="color:red">` |
| 2. Identifiant (`#id`) | **100** par ID | `#header` → `(0, 1, 0, 0)` |
| 3. Classe, pseudo-classe, attribut | **10** chacun | `.btn:hover` → `(0, 0, 2, 0)` |
| 4. Élément, pseudo-élément | **1** chacun | `ul li a::after` → `(0, 0, 0, 4)` |

> `*` a une spécificité de `0`. Les combinateurs (`>`, `+`, `~`) n'ajoutent rien au score.

---

## 4. Variables CSS

Déclarées dans `:root` avec le préfixe `--`, et appelées avec `var(--nom)` :

```css
:root {
    --violet-junia: #4a2d6f;
    --texte-clair: #ffffff;
}

header {
    background-color: var(--violet-junia);
    color: var(--texte-clair);
}
```

---

## 5. Propriétés essentielles

### 5.1 Couleurs et unités
- **Couleurs :** mots-clés (`red`, `navy`), `rgb(r, g, b)` / `rgba(r, g, b, alpha)`, hexadécimal (`#FF0000`).
- **Unités absolues :** `cm`, `mm`, `in`, `pt` ($1/72$ in), `pc`.
- **Unités relatives :**
  - `px` : pixel d'écran.
  - `%` : pourcentage par rapport au parent.
  - `em` : relatif à la `font-size` de l'élément parent.
  - `rem` : relatif à la `font-size` de la racine (`html`).

### 5.2 Texte et polices
- **Polices (`font-`) :** `font-family`, `font-style` (`italic`), `font-weight` (`bold`, `100`–`900`), `font-size`, `font-variant` (`small-caps`).  
  Forme courte : `font: style variant weight size family;` (taille et famille obligatoires).
- **Texte (`text-`) :** `text-align` (`left`, `right`, `center`, `justify`), `text-transform` (`uppercase`, `lowercase`, `capitalize`), `text-decoration` (`none`, `underline`), `text-indent`, `text-shadow: dx dy flou couleur;`.
- **Espacement & couleur :** `line-height`, `letter-spacing`, `word-spacing`, `color`.

### 5.3 Arrière-plan (`background-`)
- `background-color`, `background-image: url(...)` (supporte plusieurs images séparées par des virgules).
- `background-repeat` (`no-repeat`, `repeat-x`, `repeat-y`).
- `background-position` (`left top`, `center`, `right bottom`, etc.).
- `background-size` (`contain`, `cover`, dimensions).
- `background-attachment` (`scroll`, `fixed`).
- `background: linear-gradient(135deg, couleur1, couleur2);` pour un dégradé.

---

## 6. Le Modèle de Boîte (*Box Model*)

Tout élément HTML est une boîte rectangulaire composée de l'intérieur vers l'extérieur :
**Contenu** (`width` / `height`) → **Padding** (marge interne) → **Border** (bordure) → **Margin** (marge externe).

### 6.1 Propriété `display`
- `block` : occupe toute la largeur, retour à la ligne ; accepte `width`, `height`, `margin`, `padding`, `border`.
- `inline` : occupe la largeur du contenu, sur la même ligne ; `width`/`height` et `margin-top`/`bottom` ignorés (ex : `<a>`, `<span>`, `<label>`).
- `inline-block` : sur la même ligne mais accepte `width`/`height`.
- `none` : masque complètement l'élément (utile pour des infobulles/résumés au `:hover`).

### 6.2 `border`, `margin`, `padding`, `box-sizing`
- **`border` :** `border-style` est obligatoire (`solid`, `dotted`, `dashed`, `none`...).  
  Forme courte : `border: 2px solid #4a2d6f;`. Coins arrondis : `border-radius: 10px;`.
- **Raccourcis `margin` / `padding` :**
  - 4 valeurs : `haut droite bas gauche` (sens horaire).
  - 3 valeurs : `haut gauche/droite bas`.
  - 2 valeurs : `haut/bas gauche/droite`.
  - Centrer un bloc horizontalement : `width: 50%; margin: auto;` (à ne pas confondre avec `text-align: center;` qui centre le texte).
- **`box-sizing` :**
  - Par défaut (`content-box`) : `width` et `height` ne mesurent **que le contenu**, donc `padding` et `border` s'ajoutent et peuvent faire déborder la boîte.
  - **`box-sizing: border-box;`** (bonne pratique globale sur `*`) : `width` et `height` incluent **contenu + padding + border**.

### 6.3 Autres propriétés vues en TP2
- **Tableaux :** `border-collapse: collapse;` pour coller les bordures des cellules.
- **Ombres de boîte :** `box-shadow: 2px 2px 5px couleur;`.
- **Formulaires :** `outline-style: none;` (pour retirer le contour par défaut au `:focus`), `cursor: pointer;` (main au survol des boutons).
- **Validation CSS :** **https://jigsaw.w3.org/css-validator/**.
