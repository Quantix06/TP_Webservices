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
| [01 — Cahier des charges](docs/01-cahier-des-charges.md) | Contexte, exigences BF/BN interprétées, dictionnaire des données, conventions, endpoints, codes d'erreurs, identification des tâches |
| [02 — Diagrammes](docs/02-diagrammes.md) | Diagramme de classes, modèle ER, arborescence REST, architecture, diagrammes de séquence (Mermaid) |
| [03 — Répartition des tâches](docs/03-repartition-des-taches.md) | Rôles, affectation des tâches, dépendances, planning (Gantt) |
| [04 — Questions au client](docs/04-questions.md) | Points flous du sujet et hypothèses par défaut |

## Aperçu du modèle

```mermaid
classDiagram
    direction LR
    User "1" --> "0..*" Boat : possède
    User "1" --> "0..*" Trip : organise
    User "1" --> "0..*" Booking : réserve
    User "1" --> "0..1" Logbook : tient
    Logbook "1" *-- "0..*" LogbookPage : contient
    Trip "0..*" --> "1" Boat : utilise
    Trip "1" *-- "1..*" TripSlot : se déroule sur
    Booking "0..*" --> "1" Trip : concerne
```

## Livrables attendus

- [ ] Code source de l'API (ce dépôt)
- [ ] Spécification OpenAPI 3.1 — `openapi/openapi.yaml`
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
