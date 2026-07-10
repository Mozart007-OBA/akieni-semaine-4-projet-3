# Dashboard Admin Layout

Un tableau de bord administrateur moderne, responsive et complet réalisé avec Flexbox et CSS Grid.

## Description

Ce projet présente un layout complet de dashboard admin avec sidebar collapsible, header, cartes statistiques, tableau de données et mode sombre. Il est conçu pour être professionnel et facile à maintenir.

## Fonctionnalités

- **Sidebar** à gauche avec menu et bouton de repli
- **Header** fixe avec barre de recherche et profil utilisateur
- **4 cartes statistiques** responsives
- **Tableau de données** stylé
- **Mode sombre** complet (Dark Mode)
- **Sidebar collapsible** sur mobile
- Animations au hover sur les cartes
- Design professionnel et espacement cohérent

## Technologies utilisées

- HTML5
- CSS3 (Flexbox + Grid)
- JavaScript Vanilla
- Font Awesome (icônes)

## Structure du projet

```
dashboard-admin/
├── index.html
├── style.css
├── app.js
└──  README.md
```

## Installation

1. Clone le dépôt ou télécharge les fichiers
2. Place les fichiers dans le même dossier
3. Ouvre `index.html` dans ton navigateur

Aucune dépendance externe n’est requise (sauf Font Awesome via CDN).

## Utilisation

- Clique sur le bouton ☰ pour replier/déplier la sidebar
- Clique sur l’icône lune/soleil pour activer le mode sombre
- Le menu est interactif (état actif)
- Le design est entièrement responsive

## Personnalisation

### Changer les couleurs
Modifie les variables CSS dans `style.css` :

```
css
:root {
    --primary: #1e40af;
    --sidebar-bg: #1f2937;
}
```

### Ajouter des données

Tu peux facilement ajouter des lignes dans le tableau ou de nouvelles cartes statistiques.

## Améliorations possibles

- Graphiques avec Chart.js
- Système d’authentification
- Notifications en temps réel
- Sidebar complètement rétractable
- Version multi-pages
## Licence

Ce projet est open source et libre d’utilisation.
