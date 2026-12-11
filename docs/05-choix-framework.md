# Choix du framework — API Fisher Fans

> Équipe : Quentin · Adrien · Jean-Baptiste — décision D1 du cahier des charges — 11/12/2026

## 1. Frameworks évalués

| Framework | Langage | Points forts | Points faibles |
|---|---|---|---|
| **Effect** (`@effect/platform` HttpApi) | TypeScript | Erreurs métier typées et vérifiées à la compilation ; un même `Schema` sert à la validation, à la sérialisation et à la génération OpenAPI ; injection de dépendances (Layers) ; transactions et concurrence structurée | Courbe d'apprentissage (style fonctionnel) ; écosystème plus jeune ; API qui évolue encore |
| **NestJS** | TypeScript | Très structuré (modules, DI) ; Passport/JWT clé en main ; très documenté | Décorateurs verbeux ; OpenAPI décrite à part (`@nestjs/swagger`) donc risque de dérive ; erreurs non typées (exceptions) |
| **Fastify** | TypeScript / JS | Très performant ; validation JSON Schema + OpenAPI via `@fastify/swagger` ; léger | Peu structurant : architecture, DI et gestion d'erreurs à construire soi-même |
| **FastAPI** | Python | OpenAPI générée nativement ; validation Pydantic ; très productif | Typage non garanti à l'exécution hors Pydantic ; erreurs métier par exceptions ; performances moindres sous forte charge |
| **Spring Boot** | Java | Très mature ; Spring Security, `@Transactional`, springdoc-openapi | Lourd et verbeux ; démarrage lent ; temps de mise en route élevé pour un projet de 4 mois |

## 2. Matrice de choix

Notes de 1 (faible) à 5 (excellent), pondérées selon l'importance du critère pour Fisher Fans.

| Critère (besoin Fisher Fans) | Poids | Effect | NestJS | Fastify | FastAPI | Spring Boot |
|---|:---:|:---:|:---:|:---:|:---:|:---:|
| Erreurs métier typées — BF25, BF26, BF27 | 3 | **5** | 3 | 3 | 3 | 4 |
| Validation des entrées et des filtres — BF3–BF7, BF20–BF23 | 3 | **5** | 4 | 4 | 5 | 4 |
| Contrat OpenAPI cohérent avec le code — BN5 | 3 | **5** | 4 | 4 | 5 | 4 |
| Typage statique de bout en bout | 2 | **5** | 4 | 4 | 3 | 4 |
| Authentification JWT, middlewares — BF1 | 2 | 4 | **5** | 4 | 4 | **5** |
| Transactions et cascades — BF6, BF9, BF10, BN6 | 2 | **5** | 3 | 3 | 3 | **5** |
| Performance et montée en charge — BN7, BN8 | 2 | 4 | 3 | **5** | 3 | 4 |
| Testabilité (injection de dépendances, mocks) | 2 | **5** | 4 | 3 | 4 | 4 |
| Prise en main en 4 mois | 2 | 2 | 3 | 4 | **5** | 2 |
| Maturité, communauté, documentation | 1 | 3 | **5** | 4 | 4 | **5** |
| **Total pondéré (max 110)** | **22** | **98** | 82 | 83 | 87 | 89 |

HTTPS, JSON et versioning d'URL (BN1–BN4) sont couverts par les 5 frameworks : ce critère ne les départage pas.

## 3. Notre choix : Effect (TypeScript)

**Stack retenue** : Node.js LTS · TypeScript strict · `effect` · `@effect/platform` (HttpApi) · `@effect/sql-pg` + PostgreSQL · `@effect/vitest`.

**Pourquoi Effect répond le mieux aux besoins de Fisher Fans**

1. **Les erreurs métier sont au cœur du CDC (BF25–BF27).** Avec Effect, chaque erreur (`BoatLicenseRequired` → `FF-BOAT-001`, `NotEnoughSeats` → `FF-BOOK-002`…) est une classe `Schema.TaggedError` annotée avec son statut HTTP. Elle apparaît dans le type de retour de chaque service : le compilateur refuse un endpoint qui oublie de déclarer ou de traiter une erreur. Avec NestJS, Fastify ou FastAPI, ce sont des exceptions que rien ne vérifie.
2. **Une seule source de vérité pour le contrat (BN5).** Les endpoints sont décrits de façon déclarative (`HttpApiGroup`, `HttpApiEndpoint`) avec des `Schema` qui servent à la fois à **valider** les requêtes (filtres BF20–BF23, corps BF3–BF7), à **sérialiser** les réponses et à **générer** la spécification OpenAPI et la page Swagger (livrable L3). Le code ne peut pas diverger de la documentation.
3. **Des règles transactionnelles fiables.** Les réservations concurrentes (BF6), les annulations en cascade (BF9, BF10, BF15) et la suppression propagée (BN6) s'écrivent avec `sql.withTransaction` : en cas d'erreur, tout est annulé et l'erreur reste typée.
4. **Testabilité et architecture.** Les dépôts, le service JWT ou l'horloge sont des services fournis par des *Layers* : on les remplace par des versions de test sans framework de mock, ce qui facilite la couverture de chaque règle métier avant la recette client.
5. **Performance et montée en charge (BN7, BN8).** Concurrence structurée (fibres), timeouts, gestion automatique des ressources (pool de connexions) et API sans état : l'API reste stable sous les pics de trafic, avec la télémétrie OpenTelemetry disponible si besoin.

**Risques identifiés et parades**

| Risque | Parade |
|---|---|
| Courbe d'apprentissage du style fonctionnel | `Effect.gen` s'écrit comme du `async/await` ; une semaine de montée en compétence en décembre ; Quentin pose les patterns (erreurs, services, endpoints) dans le socle que les autres réutilisent |
| Écosystème plus jeune, API qui évolue | Versions figées dans `package.json` ; documentation officielle et Discord Effect très actifs |
| La spec générée par Effect peut ne pas sortir en OAS 3.2 (version demandée par le client) | `openapi/openapi.yaml` (3.2) reste le livrable de référence ; un test en CI compare les chemins et schémas générés avec ce fichier |

**Conclusion** : Spring Boot et FastAPI sont des alternatives solides, mais Effect est le seul à garantir **à la compilation** ce que le cahier des charges exige le plus : des erreurs métier explicites, une validation systématique et un contrat OpenAPI toujours fidèle au code. Ce gain de fiabilité compense largement l'effort d'apprentissage sur un projet de 4 mois.
