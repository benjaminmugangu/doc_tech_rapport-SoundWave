# Song Service — Documentation Technique

## Rôle

Lecture/consultation du catalogue: albums et chansons. Cache Redis pour réduire la latence.

## Organisation

- `src/index.ts`: bootstrap Express, CORS, routes `/api/v1`, création client Redis
- `src/route.ts`: endpoints GET
- `src/controller.ts`: logique + cache Redis (30 min)
- `src/config/db.ts`: connexion Neon Postgres
- `src/TryCatch.ts`: wrapper erreurs

## Endpoints

| Méthode | Route                     | Auth   | Description                        |
|--------:|---------------------------|--------|------------------------------------|
| GET     | `/api/v1/album/all`       | Public | Liste des albums                   |
| GET     | `/api/v1/song/all`        | Public | Liste des chansons                 |
| GET     | `/api/v1/album/:id`       | Public | Détails d’un disque + ses chansons |
| GET     | `/api/v1/song/:id`        | Public | Détail d’une chanson               |

## Caching Redis

- TTL: 1800s. Clés: `albums`, `songs`, `album_songs_{id}`
- En cas de _cache hit_, réponse directe du cache; sinon requête Postgres puis `set` avec TTL

## Dépendances clés

- `@neondatabase/serverless`, `redis`, `express`, `cors`, `dotenv`

## Environnement

- `PORT`
- `DB_URL` (Neon Postgres, SSL required)
- `Redis_Host`, `Redis_Port`, `Redis_Password`

## Performance

- Accès en lecture optimisé via Redis
- Requêtes SQL simples indexables sur `albums.id`, `songs.id`, `songs.album_id`

## Exécution locale

```bash
npm install
npm run dev
```
- Vérifiez la connectivité Redis et Postgres (Neon) avant de démarrer.
