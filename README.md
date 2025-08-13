# SoundWave — Documentation Globale

Ce dossier décrit l’architecture microservices, les flux, les dépendances, la sécurité et les bonnes pratiques du projet SoundWave.

## Vue d’ensemble

- __Architecture__: microservices indépendants (Node.js + Express) + frontend (React/Vite)
- __Services__:
  - `user service/` (authentification, profils, playlist utilisateur — MongoDB Atlas)
  - `song service/` (catalogue disques/chansons — PostgreSQL Neon + Redis cache)
  - `admin service/` (gestion de contenu, upload Cloudinary — PostgreSQL Neon + Redis invalidation)
  - `frontend/` (React, Vite, Tailwind, i18n FR)
- __Communication__: HTTP REST, JSON. Auth: JWT (Bearer).
- __Stockage__: MongoDB (users), Postgres (albums, songs), Cloudinary (médias), Redis (cache).

## Diagramme d’architecture (haut niveau)

```mermaid
flowchart LR
  subgraph Frontend
    A[React (Vite)]
  end
  subgraph Backends
    U[User Service\nMongoDB]
    S[Song Service\nPostgres + Redis]
    M[Admin Service\nPostgres + Cloudinary + Redis]
  end
  A -- REST /api --> U
  A -- REST /api --> S
  A -- REST /api (admin) --> M
  M -- invalide cache --> S
  U <--> MongoDB[(MongoDB Atlas)]
  S <--> Postgres[(Neon Postgres)]
  M <--> Postgres
  S <--> Redis[(Redis Cloud)]
  M <--> Redis
  M <--> Cloudinary[(Cloudinary)]
```

## Flux principaux

- __Auth__ (`user service`): inscription, connexion JWT, profil, playlist utilisateur.
- __Catalogue__ (`song service`): listes disques/chansons, détails, chansons d’un disque. Cache Redis (30 min) par clés: `albums`, `songs`, `album_songs_{id}`.
- __Backoffice__ (`admin service`): création/suppression d’albums et chansons, upload (Cloudinary), ajout de miniature, invalidation Redis (`albums`, `songs`). Accès réservé `role=admin`.

## Conventions & bonnes pratiques

- __SOLID__ et découpage clair: `route.ts`, `controller.ts`, `model.ts|config`, `middleware.ts`, `TryCatch.ts`.
- __Gestion d’erreurs__: wrapper `TryCatch` pour centraliser les erreurs async.
- __Sécurité__:
  - JWT signé via `JWT_SEC` (en-tête `Authorization: Bearer <token>`)
  - Vérification `role` côté admin
  - CORS explicite, `express.json()`
  - Ne pas committer les secrets (.env) en production
- __Perf__:
  - Cache Redis côté lecture (song service)
  - Invalidation ciblée côté admin
- __CI/CD__ (recommandé):
  - Lint/Typecheck/Build sur PR
  - Déploiement: Frontend (Vercel), Backends (Render) + variables d’environnement

## Variables d’environnement (globales par service)

- User Service: `PORT`, `JWT_SEC`, `MONGO_URI`
- Song Service: `PORT`, `DB_URL`, `Redis_Host`, `Redis_Port`, `Redis_Password`
- Admin Service: `PORT`, `DB_URL`, `User_URL`, `Cloud_Name`, `Cloud_Api_Key`, `Cloud_Api_Secret`, `Redis_*`

## Déploiement et Configuration de Production

Le projet est configuré pour un déploiement continu (CI/CD) via GitHub, Vercel (frontend) et Render (backend).

- **Déclencheur** : Chaque `push` sur la branche `main` déclenche automatiquement un nouveau build et déploiement.
- **Configuration des URLs** : Pour que les services communiquent en production, les URLs de développement (`localhost`) doivent être remplacées par les URLs publiques fournies par les plateformes d'hébergement.

Les fichiers suivants ont été mis à jour avec les URLs de production :

- **Backend** :
  - `admin-service/.env` (variable `User_URL`)
  - `song-service/.env` (variable `User_URL`)
- **Frontend** :
  - `frontend/src/context/UserContext.tsx` (variable `server` pour `user-service`)
  - `frontend/src/context/SongContext.tsx` (variable `server` pour `song-service`)
  - `frontend/src/pages/Admin.tsx` (variable `server` pour `admin-service`)

## Lancement en local (résumé)

- 1 terminal par dossier `user service/`, `song service/`, `admin service/`, `frontend/`
- Pour chaque service Node: `npm install` puis `npm run dev`
- Frontend: `npm install` puis `npm run dev` (Vite)
- Ajuster les `.env` et URLs (ex: `User_URL`) au besoin

Pour plus de détails, voir les README spécifiques dans chaque sous-dossier de `documentation/`.
