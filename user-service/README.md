# User Service — Documentation Technique

## Rôle

Auth JWT, gestion des utilisateurs et de la playlist utilisateur (MongoDB Atlas).

## Organisation

- `src/index.ts`: bootstrap Express, CORS, JSON, routes `/api/v1`, connexion MongoDB
- `src/route.ts`: mapping routes
- `src/controller.ts`: logique d’inscription/connexion/profil/playlist
- `src/model.ts`: schéma `User`
- `src/middleware.ts`: auth JWT (type `AuthenticatedRequest`), etc.
- `src/TryCatch.ts`: wrapper erreurs async

## Modèle de données

```ts
interface IUser {
  name: string;
  email: string; // unique
  password: string; // hash bcrypt
  role: string; // default: "user"
  playlist: string[]; // ids de chansons
}
```

## Endpoints

| Méthode | Route                        | Auth   | Description                         |
|--------:|------------------------------|--------|-------------------------------------|
| POST    | `/api/v1/user/register`      | Public | Inscription (name, email, password) |
| POST    | `/api/v1/user/login`         | Public | Connexion (email, password)         |
| GET     | `/api/v1/user/me`            | JWT    | Profil courant                      |
| POST    | `/api/v1/song/:id`           | JWT    | Toggle ajout/suppression playlist   |

### Exemples

Inscription:
```http
POST /api/v1/user/register
Content-Type: application/json

{"name":"Jean","email":"jean@example.com","password":"xxx"}
```
Réponse 201:
```json
{"message":"User Registered","user":{...},"token":"<jwt>"}
```

## Dépendances clés

- `express`, `mongoose`, `bcrypt`, `jsonwebtoken`, `cors`, `dotenv`

## Environnement

- `PORT`
- `JWT_SEC`
- `MONGO_URI`

## Sécurité

- Mots de passe hashés (`bcrypt`)
- JWT signé avec `JWT_SEC` (7 jours)
- Middleware `isAuth` protège `/user/me` et `POST /song/:id`

## Exécution locale

```bash
npm install
npm run dev
```
- Assurez-vous que `MONGO_URI` pointe vers MongoDB Atlas. 
