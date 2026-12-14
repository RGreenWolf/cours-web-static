# Cours Complet — Technologies du Web (Web Statique)

**Formation :** JUNIA ISEN — CIR1 (Semestre 1 : Web statique)  
**Enseignante :** Meryem Benyoussef  
**Source :** Synthèse complète des supports de cours (`CH01`, `CH02`, `CH05`) et des énoncés/corrigés de TP (`TP1` à `TP6`, `Projet`).

---

## Programme du module

| Fichier | Chapitre / Thème | Supports associés |
| :--- | :--- | :--- |
| [01-HTML5.md](01-HTML5.md) | **Chapitre 1 : Introduction à l'HTML5** | `CH01_HTML5.pdf`, `TP1_HTML5.pdf` |
| [02-CSS3-Selecteurs-Proprietes.md](02-CSS3-Selecteurs-Proprietes.md) | **Chapitre 2 : CSS3 — Sélecteurs et propriétés** | `Ch2_CSS3_Sélécteurs_Propriétés.pdf`, `TP2_CSS3.pdf` |
| [03-CSS3-Layout-RWD.md](03-CSS3-Layout-RWD.md) | **Chapitre 3 & 4 : Layout (Flexbox, Grid), RWD & Animations** | `TP4.pdf`, `TP3/index.html` |
| [04-SASS.md](04-SASS.md) | **Chapitre 5 : SASS / SCSS** | `CH05_SASS.pdf`, `TP5_SASS.pdf` |
| [05-Bootstrap.md](05-Bootstrap.md) | **TP6 : Introduction à Bootstrap 5** | `TP6_Bootstrap.pdf` |
| [06-Fiches-Revision.md](06-Fiches-Revision.md) | **Fiches de révision & Mémento** | Tout le programme + `ConsignesProjet.pdf` |
| [07-Entrainement-DS.md](07-Entrainement-DS.md) | **Entraînement DS (Sujet type + Corrigé)** | QCM, Positionnement, 2× Grid, Flexbox |

---

## Vue d'ensemble des technologies Web

On distingue deux grands domaines dans le développement web :

1. **Front-end** (côté navigateur / client) : construire l'interface utilisateur (**UI**) et offrir une bonne expérience utilisateur (**UX**).
   - **Langages de base :** HTML (structure/contenu), CSS (présentation/style), JavaScript (interactivité).
   - **Préprocesseurs & Frameworks CSS :** SASS, Bootstrap, Foundation, Tailwind CSS.
   - **Frameworks JS :** React, Angular, Vue.js.
2. **Back-end** (côté serveur, non visible par l'utilisateur) : traitement des données, échanges avec la base de données, génération dynamique de pages (vu au Semestre 2).
   - **Langages :** PHP, Python, Java, Node.js.
   - **Frameworks :** Laravel, CakePHP (PHP), Django, Flask (Python), Express.js (Node.js).

---

## Rappel des règles du Projet Web Statique

- **Langages autorisés :** HTML5 et CSS3 uniquement (JavaScript et frameworks CSS comme Bootstrap **interdits**).
- **Structure :** au minimum **6 pages**, avec `index.html` à la racine et les autres pages dans un dossier `html/`, CSS dans `css/`, images dans `images/`.
- **Séparation fond / forme :** aucun style CSS dans les fichiers HTML.
- **Responsive (RWD) :** chaque page doit s'adapter à au moins 3 tailles d'écran (téléphone, tablette, ordinateur) via **Flexbox** et/ou **CSS Grid** + `@media` queries.
- **Qualité :** code indenté, commenté, **valide W3C** (HTML et CSS).
