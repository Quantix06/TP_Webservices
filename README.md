# Fisher Fans — API REST

> Projet de groupe M2 Informatique 2026-2027 — Formation Web Services
> **Équipe** : Quentin · Adrien · Jean-Baptiste
> **Rendu et soutenance** : 19 mars 2027

**Fisher Fans** est une application mobile (fictive) présentée comme « le BlaBlaCar des pêcheurs en mer » :
partage de places sur des bateaux pour des sorties pêche, location et réservation de bateaux, carnet de pêche.
Ce dépôt accueille les **Web Services** (API REST) de l'application, leur spécification OpenAPI 3.1, leur documentation et leurs tests.

## Documentation de conception

| Document | Contenu |
|---|---|
| [Cahier des charges (PDF)](docs/cahier-des-charges.pdf) | Version PDF regroupant les 4 documents ci-dessous |
| [01 — Cahier des charges](docs/01-cahier-des-charges.md) | Contexte, diagramme de cas d'utilisation, exigences BF/BN interprétées, dictionnaire des données, conventions, endpoints, codes d'erreurs, identification des tâches |
| [02 — Diagramme de classes](docs/02-diagrammes.md) | Relations entre les ressources (Mermaid) et règles métier portées par le modèle |
| [03 — Répartition des tâches](docs/03-repartition-des-taches.md) | Rôles, affectation des tâches, planning |
| [04 — Questions au client](docs/04-questions.md) | Points flous du sujet et hypothèses par défaut |

## Livrables attendus

- [ ] Code source de l'API (ce dépôt)
- [x] Spécification OpenAPI 3.2 — [`openapi/openapi.yaml`](openapi/openapi.yaml) (v1 : info, servers, paths, components, tags — sans exemples)
- [ ] Documentation de l'API — Swagger UI / Redoc
- [ ] Présentation de soutenance (PDF, ≥ 10 diapositives) — `docs/soutenance/`

## Structure du dépôt (prévisionnelle)

```text
.
├── docs/            # Conception (CDC, diagrammes, répartition, questions) + soutenance
├── openapi/         # Spécification OAS 3.1
├── src/             # Code source de l'API (stack à définir)
├── tests/           # Tests unitaires, d'intégration, scénarios de recette, tests de charge
└── docker-compose.yml
```

## Démarrage

*À compléter une fois la stack technique choisie (cf. [décision D1](docs/01-cahier-des-charges.md#14-décisions-techniques-à-prendre-en-équipe)).*
L'API sera exposée en local sur `https://localhost:8443/api/v1`.
