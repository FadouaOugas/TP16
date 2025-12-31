# Application Bancaire React GraphQL

Application de gestion de comptes bancaires développée avec React et Apollo Client pour communiquer avec une API GraphQL. Projet refactorisé et personnalisé.

## Description

Cette application permet de gérer des comptes bancaires (courants et épargne) et d'effectuer des transactions (dépôts et retraits). L'interface utilisateur est moderne et responsive, construite avec React et Tailwind CSS.

## Fonctionnalités

- Création de comptes (Courant / Épargne)
- Affichage de la liste des comptes avec leurs détails
- Effectuer des dépôts sur un compte
- Effectuer des retraits depuis un compte
- Historique complet des transactions
- Mise à jour automatique des soldes

## Stack Technique

- React 18.2.0
- Apollo Client 3.8.0
- GraphQL 16.8.1
- Tailwind CSS 3.3.5
- React Scripts 5.0.1

## Installation

### Prérequis

- Node.js (version 14 ou supérieure)
- npm ou yarn
- Backend GraphQL accessible sur le port 8082

### Étapes d'installation

1. Installez les dépendances :
```bash
npm install
```

2. Assurez-vous que le backend GraphQL est démarré et accessible sur `http://localhost:8082`

## Utilisation

### Démarrage de l'application

Pour démarrer l'application en mode développement :

```bash
npm start
```

L'application sera accessible sur `http://localhost:3000`

### Scripts disponibles

- `npm start` : Démarre l'application en mode développement
- `npm build` : Construit l'application pour la production
- `npm test` : Lance les tests
- `npm eject` : Éjecte la configuration (irréversible)

## Configuration

L'application est configurée pour utiliser un proxy vers le backend GraphQL sur le port 8082. Cette configuration se trouve dans le fichier `package.json` :

```json
"proxy": "http://localhost:8082"
```

Les requêtes GraphQL sont envoyées vers `/graphql` qui est automatiquement redirigé vers le backend via le proxy.

## Structure du Projet

```
tp-16/
├── public/
│   └── index.html
├── src/
│   ├── apollo/
│   │   └── client.js
│   ├── components/
│   │   ├── CompteList.js
│   │   ├── CreateCompte.js
│   │   ├── TransactionForm.js
│   │   └── TransactionList.js
│   ├── graphql/
│   │   ├── queries.js
│   │   ├── mutations.js
│   │   ├── types.js
│   │   └── interfaces.js
│   ├── App.js
│   ├── App.css
│   ├── index.js
│   └── index.css
├── package.json
├── tailwind.config.js
└── README.md
```

## Notes

- Le projet nécessite un backend GraphQL fonctionnel pour fonctionner correctement
- Les données sont mises à jour en temps réel grâce au refetch automatique après les mutations
- L'interface est entièrement responsive et s'adapte à différentes tailles d'écran
