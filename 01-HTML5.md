# Chapitre 1 — Introduction à l'HTML5

> **Principe fondamental :** Toujours séparer le **fond** (le contenu et sa structure logique, gérés en **HTML**) de la **forme** (l'apparence visuelle, gérée en **CSS**).

---

## 1. Qu'est-ce que l'HTML ?

- **HTML** = *HyperText Markup Language* (langage de balisage hypertexte).
- **Ce n'est PAS un langage de programmation** : il ne permet ni d'effectuer des calculs, ni de faire des boucles ou des conditions.
- Il sert à **structurer le contenu** d'une page web (titres, paragraphes, listes, tableaux, médias, liens).
- **HTML5** est la version standard actuelle (2014), qui introduit notamment les **balises sémantiques** et les balises multimédias (`<audio>`, `<video>`).

---

## 2. Structure minimale obligatoire d'une page HTML5

```html
<!DOCTYPE html>
<html lang="fr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Titre de la page</title>
</head>
<body>
    <!-- Contenu visible de la page -->
</body>
</html>
```

| Élément | Rôle |
| :--- | :--- |
| `<!DOCTYPE html>` | Déclare la version HTML5 au navigateur. |
| `<html lang="fr">` | Balise racine ; l'attribut `lang` précise la langue principale (accessibilité & SEO). |
| `<head> ... </head>` | En-tête : métadonnées, titre de l'onglet, liens vers CSS/icônes/scripts (non affiché dans la page). |
| `<meta charset="UTF-8">` | Définit l'encodage des caractères (indispensable pour les accents). |
| `<title> ... </title>` | Titre affiché dans l'onglet du navigateur et les résultats des moteurs de recherche. |
| `<body> ... </body>` | Corps de la page : tout le contenu affiché à l'écran. |

---

## 3. Syntaxe des balises et bonnes pratiques

```html
<balise attribut1="valeur1" attribut2="valeur2">Contenu</balise>
```

- **Balises ouvrante et fermante** : `<p>Texte</p>`.
- **Balises orphelines** (auto-fermantes, sans contenu) : `<br>`, `<hr>`, `<img>`, `<meta>`, `<link>`, `<source>`.
- **Commentaire HTML** : `<!-- Voici un commentaire -->` (ignoré par le navigateur).
- **Règles de propreté :**
  - Écrire les balises et attributs en **minuscules**.
  - Toujours **fermer** les balises non orphelines et respecter l'**imbrication** (`<a><b>...</b></a>`).
  - Mettre les valeurs d'attributs entre **guillemets** (`"..."`).
  - **Indenter** proprement le code.

### Types d'affichage par défaut
- **Balises de type bloc (`block`)** : s'affichent les unes **sous les autres** et occupent toute la largeur disponible (`<h1>`–`<h6>`, `<p>`, `<div>`, `<ul>`, `<ol>`, `<table>`, `<header>`, `<main>`, `<footer>`...).
- **Balises de type en ligne (`inline`)** : s'affichent les unes **à la suite des autres** sur la même ligne (`<a>`, `<img>`, `<span>`, `<strong>`, `<em>`, `<sub>`, `<sup>`...).

---

## 4. Balises de contenu dans `<body>`

### 4.1 Titres, paragraphes et formatage
- `<h1>` à `<h6>` : niveaux hiérarchiques de titres (`<h1>` = titre principal, `<h6>` = sous-titre le plus bas). **Ne jamais choisir `<h1>`–`<h6>` pour la taille du texte** (c'est le rôle du CSS), mais pour la hiérarchie logique.
- `<p>` : paragraphe.
- `<br>` : saut de ligne forcé.
- `<strong>` : texte important (affiché en gras par défaut).
- `<em>` : emphase (affiché en italique par défaut, moins fort que `<strong>`).
- `<sup>` / `<sub>` : exposant ($x^2$) / indice ($H_2O$).
- `<pre>` : texte préformaté qui **conserve les espaces et retours à la ligne** tels quels dans le code HTML.
- `<code>`, `<blockquote>` : extrait de code, citation longue.
- `<div>` (bloc) et `<span>` (en ligne) : balises **génériques** sans sens sémantique, utilisées uniquement quand aucune balise sémantique ne convient (pour appliquer du CSS).

### 4.2 Entités HTML (caractères spéciaux)
Les navigateurs ignorent les espaces multiples et interprètent `<` et `>` comme des balises. On utilise des **entités HTML** (par nom, code décimal ou hexadécimal) :

| Symbole | Entité | Signification |
| :--- | :--- | :--- |
| `<` | `&lt;` | *Less than* |
| `>` | `&gt;` | *Greater than* |
| `&` | `&amp;` | Esperluette |
| `©` | `&copy;` ou `&#169;` | Copyright |
| ` ` | `&nbsp;` | Espace insécable |
| 😃 | `&#x1F603;` | Emoji (hexadécimal) |

### 4.3 Listes
1. **Liste ordonnée (numérotée)** : `<ol><li>...</li></ol>`
2. **Liste non ordonnée (à puces)** : `<ul><li>...</li></ul>`
3. **Liste de description / définition** :
   ```html
   <dl>
       <dt>Terme (ex : Adresse)</dt>
       <dd>Description (ex : 41 boulevard Vauban, Lille)</dd>
   </dl>
   ```
> **Imbrication :** Une sous-liste (`<ul>` ou `<ol>`) doit **toujours** être placée **à l'intérieur** d'une balise `<li>` parente, jamais directement dans `<ul>` ou `<ol>`.

### 4.4 Tableaux (`<table>`)
Structure complète :
- `<table>` : conteneur du tableau.
- `<caption>` : légende / titre du tableau.
- `<thead>`, `<tbody>`, `<tfoot>` : regroupement sémantique de l'en-tête, du corps et du pied de tableau.
- `<tr>` (*Table Row*) : ligne.
- `<th>` (*Table Header*) : cellule d'en-tête (gras et centrée par défaut).
- `<td>` (*Table Data*) : cellule de données.

**Fusion de cellules :**
- `colspan="N"` : fusionne **N colonnes** horizontalement sur une même ligne.
- `rowspan="N"` : fusionne **N lignes** verticalement sur une même colonne.

### 4.5 Liens hypertextes (`<a>`)
```html
<a href="chemin/vers/page.html" target="_blank">Texte ou image cliquable</a>
```
- `href` : URL externe (`https://...`), page interne, ou **ancre interne** (`href="#id-section"` vers un élément ayant `id="id-section"`).
- `target="_blank"` : ouvre le lien dans un nouvel onglet / nouvelle fenêtre.

**Chemins relatifs vs chemins absolus :**
- **À ne jamais utiliser :** les chemins absolus locaux (`C:\Users\...\image.png`), qui cassent dès qu'on change de machine ou qu'on héberge le site.
- **Toujours utiliser des chemins relatifs :**
  - `images/logo.png` : entre dans le dossier `images` depuis le dossier courant.
  - `../index.html` : remonte au dossier parent (`..`).

### 4.6 Médias et `<iframe>`
- **Image :** `<img src="images/photo.jpg" alt="Description de l'image">`  
  L'attribut `alt` est obligatoire (accessibilité, SEO, affiché si l'image ne charge pas). On peut l'encapsuler dans `<figure>` avec `<figcaption>`.
- **Audio / Vidéo :**
  ```html
  <video controls autoplay muted loop width="400">
      <source src="images/video.mp4" type="video/mp4">
  </video>
  ```
  Même principe pour `<audio controls><source src="son.mp3" type="audio/mpeg"></audio>`.
- **Iframe :** `<iframe>` permet d'intégrer une autre page HTML ou un contenu externe (carte Google Maps, vidéo YouTube via son lien `/embed/...`).

### 4.7 Formulaires (`<form>`)
Permettent à l'utilisateur de saisir et d'envoyer des données vers un serveur (traitées en Back-end / PHP au S2).
- `<form action="traitement.php" method="post">`
- `<fieldset>` et `<legend>` : regrouper et titrer des champs.
- `<label for="nom">` : étiquette liée au champ par `id`.
- `<input type="text|email|password|submit|reset|..." name="..." id="...">`
- `<select><option>...</option></select>` : liste déroulante.
- `<textarea name="...">` : zone de texte multiligne.

---

## 5. Structuration sémantique HTML5

Les balises sémantiques remplacent les `<div>` génériques pour donner du sens à la structure (essentiel pour l'accessibilité et le référencement) :

| Balise | Rôle |
| :--- | :--- |
| `<header>` | En-tête de la page (logo, titre, connexion). |
| `<nav>` | Menu principal de navigation. |
| `<main>` | Contenu principal unique de la page. |
| `<section>` | Groupement thématique de contenu. |
| `<article>` | Contenu autonome et réutilisable (ex : fiche livre, article de blog). |
| `<aside>` | Contenu complémentaire / indirectement lié (barre latérale, encadré). |
| `<footer>` | Pied de page (adresse, mentions, liens, réseaux sociaux). |

---

## 6. Balises de `<head>`, Référencement (SEO) et Validation

### Dans `<head>`
- `<title>` : titre de la page.
- `<meta charset="UTF-8">` : encodage.
- `<meta name="description" content="...">` : résumé affiché dans les moteurs de recherche.
- `<meta name="keywords" content="...">` : mots-clés.
- `<meta name="author" content="...">` : auteur.
- `<meta name="robots" content="index, follow">` : indique aux robots d'indexer la page et de suivre les liens.
- `<meta http-equiv="refresh" content="5;url=...">` : redirection automatique.
- `<link rel="icon" href="images/icon.ico" type="image/x-icon">` : favicon.
- `<link rel="stylesheet" href="css/style.css">` : feuille de style CSS externe.
- `<style>` / `<script>` : CSS interne / JavaScript.

### Bonnes pratiques de référencement (SEO)
- `<title>` pertinent et unique par page.
- URLs propres contenant des mots-clés.
- Hiérarchie claire des titres (`<h1>` à `<h6>`) et balises sémantiques.
- Attributs `alt` descriptifs sur toutes les images.
- Balises `<meta>` (`description`, `keywords`, `robots`) renseignées.

### Validation W3C
Toujours vérifier la conformité du code HTML sur **https://validator.w3.org/**.
