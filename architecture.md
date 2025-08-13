# Architecture Microservices

## Diagramme détaillé

```mermaid
flowchart TB
  subgraph Client
    FE[Frontend React/Vite]
  end
  subgraph Services
    US[User Service\nExpress]
    SS[Song Service\nExpress]
    AS[Admin Service\nExpress]
  end
  subgraph Data
    MONGO[(MongoDB Atlas)]
    PG[(Neon Postgres)]
    REDIS[(Redis Cloud)]
    CLD[(Cloudinary)]
  end

  FE -->|/api/v1/user/*| US
  FE -->|/api/v1/song/*| SS
  FE -->|/api/v1/admin/*| AS

  US <--> MONGO
  SS <--> PG
  SS <--> REDIS
  AS <--> PG
  AS <--> REDIS
  AS <--> CLD

  AS -. invalide .-> REDIS
```

## Communication

- __Sync__: REST JSON sur HTTP. Prefix commun: `/api/v1` au sein de chaque service.
- __Auth__: JWT Bearer (créé par User Service) consommé par Frontend et Admin Service.
- __Couplage__: faible via HTTP; bases séparées, schémas dédiés.

## Dépendances inter-services

- Frontend consomme: User, Song, Admin.
- Admin publie des modifications (DB + Cloudinary) et invalide Redis pour que Song retourne des données fraîches.
- Song ne dépend pas d’User pour la lecture publique (endpoints GET). 

## Patterns

- `TryCatch` pour handlers; `middleware` pour auth/upload; `config` pour DB/Redis/cloud; `route` pour mapping HTTP; `controller` pour logique métier.

## Déploiement (recommandé)

- Frontend: Vercel
- Backends: Render.com (1 service = 1 instance)
- Secrets: variables d’environnement côté plateforme
- Réécriture des URLs internes: ex `User_URL` doit pointer vers l’URL publique du User Service en prod
