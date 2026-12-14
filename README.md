# SportSee

Tableau de bord d'analytics sportives : page de profil d'un utilisateur affichant son activité, ses sessions, ses performances, son score et ses données nutritionnelles sous forme de graphiques. Projet de formation OpenClassrooms (projet 12).

Ce dépôt contient uniquement le front-end React. Les données proviennent d'une API HTTP externe, qui n'est pas incluse dans le dépôt.

## Fonctionnalités

- **Accueil** (`/`) : interrupteur de sélection de l'utilisateur (identifiants 12 et 18), mémorisé dans le `localStorage`.
- **Profil** (`/user/:userId`) :
  - activité quotidienne (diagramme en barres) ;
  - durée moyenne des sessions (courbe) ;
  - performances par type d'activité (radar) ;
  - score du jour (diagramme circulaire) ;
  - chiffres clés : calories, protéines, glucides, lipides.
- Messages de chargement et d'erreur lorsque l'API ne répond pas.
- Toute autre route redirige vers l'accueil.

## Stack

| Élément | Version (package.json) |
|---|---|
| React / React DOM | ^18.3.1 |
| React Router DOM | ^6.26.1 |
| Recharts | ^2.12.7 |
| Axios | ^1.7.4 |
| react-switch | ^7.0.0 |
| react-icons | ^5.3.0 |
| react-scripts (Create React App) | 5.0.1 |

## Architecture

```
.
├── public/                    # Gabarit HTML, manifest, icônes
└── src/
    ├── index.js               # Point d'entrée (BrowserRouter)
    ├── App.js                 # Routes et utilisateur sélectionné
    ├── pages/
    │   └── ProfilePage.js     # Chargement des données et mise en page du profil
    ├── components/            # Navbar, Sidebar, Header, SwitchUser,
    │                          #   ActivityChart, SessionsChart, PerformanceChart,
    │                          #   ScoreChart, NutritionInfo, icons/
    └── services/
        ├── apiService.js      # Appels HTTP à l'API (Axios)
        └── dataFormatter.js   # Normalisation des données utilisateur
```

## Dépendance à l'API backend

Le front interroge une API dont l'adresse est codée en dur dans `src/services/apiService.js` : `http://localhost:3000`. Quatre routes sont appelées en `GET` :

| Route | Données |
|---|---|
| `/user/:id` | Informations, score du jour, chiffres clés |
| `/user/:id/activity` | Sessions d'activité quotidienne |
| `/user/:id/average-sessions` | Durée moyenne des sessions |
| `/user/:id/performance` | Performances par type d'activité |

Chaque réponse est attendue sous la forme `{ "data": ... }`. `dataFormatter.js` accepte le score sous le nom `todayScore` ou `score`.

L'API doit être démarrée avant le front. Comme elle occupe le port 3000, qui est aussi le port par défaut du serveur de développement Create React App, celui-ci propose au démarrage d'utiliser un autre port : il faut l'accepter.

## Prérequis

- Node.js et npm (aucune version imposée dans `package.json`).
- L'API backend SportSee, lancée localement sur le port 3000.

## Installation

```bash
git clone https://github.com/Oualid-coder/sportsee-p12-2024.git
cd sportsee-p12-2024
npm install
```

## Lancement

```bash
npm start         # serveur de développement
npm run build     # build de production dans build/
```

## Tests

Le script `npm test` (`react-scripts test`) existe, mais le seul fichier de test, `src/App.test.js`, est celui généré par Create React App et n'a pas été adapté à l'application. Il n'y a donc pas de tests propres au projet.

## Variables d'environnement

Aucune. L'URL de l'API n'est pas configurable sans modifier `src/services/apiService.js`.

## Déploiement / CI

Aucune configuration de déploiement ni d'intégration continue dans le dépôt.

## Points à confirmer

- Le dépôt de l'API backend à utiliser n'est référencé nulle part dans le code ; seuls son adresse et ses quatre routes sont connues.
- `src/App.test.js` recherche un texte absent de l'application et monte `App` sans routeur : il échoue vraisemblablement (test non exécuté).
- `prop-types` est importé dans `SessionsChart.js` sans être déclaré dans `package.json`.
- `express` est déclaré dans les dépendances mais n'est importé nulle part dans `src/`.
- Les liens « Réglage » et « Communauté » de la barre de navigation pointent vers des routes non définies, qui redirigent vers l'accueil.
