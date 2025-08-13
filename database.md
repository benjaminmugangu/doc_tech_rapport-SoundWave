# Base de Données & Modèles

## MongoDB (User Service)

Collection `users` (mongoose):

```ts
interface IUser {
  name: string;
  email: string; // unique
  password: string; // hashé
  role: string; // default: "user"
  playlist: string[]; // ids de chansons (string)
}
```

Connexion: `mongoose.connect(MONGO_URI, { dbName: "spotify" })`

## PostgreSQL (Song/Admin Services)

Tables utilisées (via Neon Postgres):

- `albums(id, title, description, thumbnail, created_at, ...)`
- `songs(id, title, description, audio, thumbnail, album_id, created_at, ...)`

Extraits côté contrôleurs:

```sql
-- Albums
SELECT * FROM albums;
INSERT INTO albums (title, description, thumbnail) VALUES (...);
DELETE FROM albums WHERE id = $id;

-- Songs
SELECT * FROM songs;
SELECT * FROM songs WHERE album_id = $id;
INSERT INTO songs (title, description, audio, album_id) VALUES (...);
UPDATE songs SET thumbnail = $url WHERE id = $id;
DELETE FROM songs WHERE id = $id;
```

## Cloudinary (Admin Service)

- Dossiers: `albums/` (thumbnails), `songs/` (audio, resource_type: video)
- Variables: `Cloud_Name`, `Cloud_Api_Key`, `Cloud_Api_Secret`

## Redis (Song/Admin)

- Hôte/port/mot de passe fournis par Redis Cloud
- Clés:
  - `albums` (liste albums)
  - `songs` (liste chansons)
  - `album_songs_{id}` (songs + album d’un disque)
- TTL: 1800 secondes (30 min)
- Invalidation côté Admin: `del("albums")`, `del("songs")`
