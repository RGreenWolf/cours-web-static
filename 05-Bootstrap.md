# TP6 — Introduction à Bootstrap 5

**Bootstrap** (version 5.3 utilisée en TP) est un **framework CSS** : une grande feuille de style CSS déjà écrite contenant des milliers de classes prêtes à l'emploi. Au lieu d'écrire du CSS à la main, on applique des classes directement sur les balises HTML.

> **Rappel Projet :** Bootstrap est **interdit** dans le projet final de Web Statique (HTML5 + CSS3 purs uniquement).

---

## 1. Chargement via CDN

On inclut le fichier CSS minifié de Bootstrap dans `<head>` via un **CDN** (*Content Delivery Network*, nécessite une connexion internet) :

```html
<meta name="viewport" content="width=device-width, initial-scale=1">
<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.8/dist/css/bootstrap.min.css">
```

---

## 2. La Grille Responsive (12 colonnes)

La grille repose sur trois niveaux : `container` → `row` → `col-*`.  
Une ligne (`row`) est divisée en **12 colonnes**. Si la somme dépasse 12, le bloc suivant passe automatiquement à la ligne.

```html
<div class="container">
    <div class="row g-4"> <!-- g-4 : gouttière (espace) entre les blocs -->
        <div class="col-12 col-md-6 col-lg-4">Bloc A</div>
        <div class="col-12 col-md-6 col-lg-4">Bloc B</div>
        <div class="col-12 col-md-6 col-lg-4">Bloc C</div>
    </div>
</div>
```

### Points de rupture (*Breakpoints* — approche *Mobile First*)
- **Sans préfixe** (`col-12`) : s'applique dès `0 px` (toutes largeurs).
- `sm` : `>= 576 px`
- `md` : `>= 768 px` (tablette)
- `lg` : `>= 992 px` (ordinateur)
- `xl` / `xxl` : `>= 1200 px` / `>= 1400 px`

> **Règle d'or :** La grille (`row`, `col-*`) gère **le placement**, le composant (`card`, etc.) gère **l'apparence**. On place toujours le composant **à l'intérieur** d'une colonne.

---

## 3. Classes utilitaires

### 3.1 Espacements : `{propriété}{côté}-{taille}`
- **Propriété :** `m` (`margin`) ou `p` (`padding`).
- **Côté :** `t` (top), `b` (bottom), `s` (start/gauche), `e` (end/droite), `x` (gauche+droite), `y` (haut+bas), ou rien (les 4 côtés).
- **Taille :** de `0` à `5` (ou `auto`, ex : `ms-auto` pour pousser à droite).
- Exemples : `mb-3`, `py-5`, `p-3`, `my-4`.

### 3.2 Couleurs, texte et boutons
- **Couleurs sémantiques :** `primary`, `secondary`, `success`, `danger`, `warning`, `info`, `light`, `dark`.
- **Préfixes :**
  - `bg-*` : couleur de fond.
  - `text-*` : couleur de texte (ou alignement : `text-center`).
  - `text-bg-*` : règle automatiquement le fond **et** un texte contrasté lisible (ex : `text-bg-warning`).
  - `fw-bold` : texte en gras ; `display-4` : très grand titre ; `lead` : paragraphe d'introduction.
- **Boutons :** `btn` donne la forme, `btn-primary` (ou `btn-outline-primary`, `btn-lg`) donne la couleur et la taille. Fonctionne aussi sur `<a class="btn btn-primary">`.

---

## 4. Composants (Documentation)

On ne les apprend pas par cœur : on les copie depuis `getbootstrap.com/docs/5.3` et on les adapte :
- **Barre de navigation (`navbar`) :**
  ```html
  <nav class="navbar navbar-expand bg-dark" data-bs-theme="dark">
      <div class="container">
          <a class="navbar-brand" href="#">PixelJam</a>
          <ul class="navbar-nav ms-auto">
              <li class="nav-item"><a class="nav-link" href="#programme">Programme</a></li>
          </ul>
      </div>
  </nav>
  ```
- **Carte (`card`) :** `.card` contenant `.card-header`, `.card-body`, `.card-title`, `.card-text`.

---

## 5. Personnaliser (surcharger) Bootstrap

**On ne modifie jamais le fichier Bootstrap.** On crée son propre `style.css` et on le charge **après** Bootstrap dans `<head>` (la dernière règle lue gagne) :

```html
<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.8/dist/css/bootstrap.min.css">
<link rel="stylesheet" href="style.css">
```

- **Ajouter une classe dédiée** plutôt que modifier `.bg-dark` globalement (ex : `.hero { background: linear-gradient(135deg, #12102a, #7b2ff7); }`).
- **Redéfinir les variables CSS Bootstrap** (ex : variables `--bs-btn-*` d'un bouton) :
  ```css
  .btn-primary {
      --bs-btn-bg: #7b2ff7;
      --bs-btn-border-color: #7b2ff7;
      --bs-btn-hover-bg: #5a1fc0;
      --bs-btn-hover-border-color: #5a1fc0;
  }
  ```
