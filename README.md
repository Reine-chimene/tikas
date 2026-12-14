# Tikas - Tikar cultural website

Full-stack website about the Tikar people of Cameroon: history and origins, a dictionary of the language, lessons, events, a photo gallery and a contact form. A protected admin area lets you add words, lessons and photos.

## Stack

| Part | Technologies |
|---|---|
| Frontend (`client/`) | React 19, React Router, React Bootstrap, Axios |
| API (`server/`) | Node.js, Express 5, PostgreSQL (`pg`), JWT, bcryptjs, Multer (image uploads), Helmet |

## Run locally

Requirements: Node.js and a PostgreSQL database.

```bash
# API (port 5000 by default)
cd server
npm install
# create a .env file: DB_USER, DB_PASSWORD, DB_HOST, DB_PORT, DB_NAME, JWT_SECRET
node index.js

# Frontend
cd ../client
npm install
npm start
```

## API routes

`/api/auth`, `/api/dictionary`, `/api/lessons`, `/api/events`, `/api/team`, `/api/messages`, `/api/gallery`
