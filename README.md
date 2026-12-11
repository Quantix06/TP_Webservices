# Fisher Fans — API REST

> Projet de groupe M2 Informatique 2026-2027 — Formation Web Services
> **Équipe** : Quentin · Adrien · Jean-Baptiste
> **Rendu et soutenance** : 19 mars 2027

**Fisher Fans** est une application mobile (fictive) présentée comme « le BlaBlaCar des pêcheurs en mer » :
partage de places sur des bateaux pour des sorties pêche, location et réservation de bateaux, carnet de pêche.
Ce dépôt accueille les **Web Services** (API REST) de l'application, leur spécification OpenAPI 3.2, leur documentation et leurs tests.

## Documentation de conception

| Document | Contenu |
|---|---|
| [Cahier des charges (PDF)](docs/cahier-des-charges.pdf) | Version PDF regroupant les 4 documents ci-dessous |
| [01 — Cahier des charges](docs/01-cahier-des-charges.md) | Contexte, diagramme de cas d'utilisation, exigences BF/BN interprétées, dictionnaire des données, conventions, endpoints, codes d'erreurs, identification des tâches |
| [02 — Diagramme de classes](docs/02-diagrammes.md) | Relations entre les ressources (Mermaid) et règles métier portées par le modèle |
| [03 — Répartition des tâches](docs/03-repartition-des-taches.md) | Rôles, affectation des tâches, planning |
| [04 — Questions au client](docs/04-questions.md) | Points flous du sujet, hypothèses et réponses du client |
| [05 — Choix du framework](docs/05-choix-framework.md) ([PDF](docs/choix-framework.pdf)) | Évaluation de 5 frameworks, matrice de choix, justification du choix d'Effect |

## Livrables attendus

- [ ] Code source de l'API (ce dépôt)
- [x] Spécification OpenAPI 3.2 — [`openapi/openapi.yaml`](openapi/openapi.yaml) (v1 : info, servers, paths, components, tags — sans exemples)
- [ ] Documentation de l'API — Swagger UI / Redoc
- [ ] Présentation de soutenance (PDF, ≥ 10 diapositives) — `docs/soutenance/`

## Structure du dépôt (prévisionnelle)

```text
.
├── docs/            # Conception (CDC, diagrammes, répartition, questions) + soutenance
├── openapi/         # Spécification OAS 3.2
├── src/             # Code source de l'API (TypeScript + Effect)
├── tests/           # Tests unitaires, d'intégration, scénarios de recette, tests de charge
└── docker-compose.yml
```

## Démarrage

*À compléter* — stack retenue : **Effect** (TypeScript) + PostgreSQL, cf. [choix du framework](docs/05-choix-framework.md).
L'API sera exposée en local sur `https://localhost:8443/api/v1`.
