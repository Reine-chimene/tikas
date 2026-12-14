# Tikas – site culturel Tikar

Site web full stack consacré au peuple Tikar du Cameroun : histoire et origines, dictionnaire de la langue, leçons, événements, galerie photo et formulaire de contact. Un espace d'administration protégé permet d'ajouter des mots, des leçons et des photos.

## Stack

| Partie | Technologies |
|---|---|
| Frontend (`client/`) | React 19, React Router, React Bootstrap, Axios |
| API (`server/`) | Node.js, Express 5, PostgreSQL (`pg`), JWT, bcryptjs, Multer (upload d'images), Helmet |

## Lancer en local

Prérequis : Node.js et une base PostgreSQL.

```bash
# API (port 5000 par défaut)
cd server
npm install
# créer un fichier .env : DB_USER, DB_PASSWORD, DB_HOST, DB_PORT, DB_NAME, JWT_SECRET
node index.js

# Frontend
cd ../client
npm install
npm start
```

## Routes de l'API

`/api/auth`, `/api/dictionary`, `/api/lessons`, `/api/events`, `/api/team`, `/api/messages`, `/api/gallery`
