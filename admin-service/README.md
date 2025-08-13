# Admin Service — Documentation Technique

## Rôle

Backoffice pour créer/supprimer albums et chansons, uploader médias Cloudinary, gérer miniatures. Invalide le cache Redis consommé par le Song Service.

## Organisation

- `src/index.ts`: bootstrap Express, CORS, JSON, routes `/api/v1`, client Redis
- `src/route.ts`: endpoints protégés par `isAuth` + `uploadFile` (multer)
- `src/controller.ts`: logique métier (Cloudinary + SQL + invalidation Redis)
- `src/middleware.ts`: auth JWT (rôle admin) + upload (multer)
- `src/config/db.ts`, `src/config/dataUri.ts`: Postgres + conversion buffer
- `src/TryCatch.ts`

## Endpoints

| Méthode | Route                   | Auth        | Description                              |
|--------:|-------------------------|-------------|------------------------------------------|
| POST    | `/api/v1/album/new`     | JWT admin   | Créer un album (+ thumbnail via file)    |
| POST    | `/api/v1/song/new`      | JWT admin   | Ajouter une chanson (upload audio)       |
| POST    | `/api/v1/song/:id`      | JWT admin   | Ajouter/modifier la miniature d’un song  |
| DELETE  | `/api/v1/album/:id`     | JWT admin   | Supprimer un album (+ cascade songs)     |
| DELETE  | `/api/v1/song/:id`      | JWT admin   | Supprimer une chanson                     |

### Exemple (création album)

```bash
curl -X POST \
  -H "Authorization: Bearer <jwt-admin>" \
  -F "title=Mon Disque" \
  -F "description=Description" \
  -F "file=@thumbnail.jpg" \
  https://<admin-service>/api/v1/album/new
```

## Dépendances clés

- `multer`, `cloudinary`, `redis`, `express`, `cors`, `dotenv`, `@neondatabase/serverless`

## Environnement

- `PORT`
- `DB_URL` (Neon Postgres)
- `User_URL` (URL du User Service si vérif token déléguée)
- `Cloud_Name`, `Cloud_Api_Key`, `Cloud_Api_Secret`
- `Redis_Host`, `Redis_Port`, `Redis_Password`

## Sécurité

- Vérification JWT + `role === "admin"`
- Validation input (présence de fichier, existence d’album/song)
- Invalidation Redis ciblée: `albums` et/ou `songs`

## Exécution locale

```bash
npm install
npm run dev
```
- Prérequis: accès Cloudinary, Postgres, Redis opérationnels.
