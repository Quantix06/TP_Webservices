# Répartition des tâches et planning

> Équipe : **Quentin**, **Adrien**, **Jean-Baptiste** (JB)
> Les identifiants `Txx` renvoient au WBS du [cahier des charges §11](01-cahier-des-charges.md#11-identification-des-tâches-wbs).
> Cette répartition est une **proposition** à valider en équipe lors de la première séance.

---

## 1. Principe de répartition

Le découpage est **vertical par domaine métier** : chaque membre est responsable de bout en bout de ses ressources
(spécification OAS → code → tests → scénarios de recette), plus un **sujet transverse**.
Cela limite les conflits Git et rend chacun capable de présenter sa partie lors de la recette.

| Membre | Rôle proposé | Domaines métier | Sujets transverses |
|---|---|---|---|
| **Quentin** | Chef de projet (proposition) | Authentification, Utilisateurs, RGPD | Socle technique, conventions, gestion des erreurs, sécurité, coordination de la soutenance |
| **Adrien** | Référent données & performance | Bateaux (dont géolocalisation), Carnet de pêche | Base de données, Docker, performance et montée en charge, données de démo |
| **Jean-Baptiste** | Référent qualité & documentation | Sorties pêche, Réservations | Intégration continue, consolidation OAS, documentation API, recette client |

Équilibre de charge estimé (hors tâches communes) :

| Membre | Charge estimée |
|---|---|
| Quentin | ≈ 16,5 j |
| Adrien | ≈ 16 j |
| Jean-Baptiste | ≈ 16 j |

---

## 2. Affectation détaillée

### 2.1 Quentin

| ID | Tâche | Exigences | Estim. |
|---|---|---|---|
| T02 | Questions au client et intégration des réponses | — | 0,5 |
| T04 | Initialisation du dépôt, conventions Git, GitHub Projects | L1 | 0,5 |
| T10 | Conventions REST (versioning, pagination, filtres, tri) | BN1, BN4 | 1 |
| T11 | Catalogue des codes d'erreurs + schéma Problem Details | BF25 | 0,5 |
| T12 | Spécification OAS : `auth` + `users` | BN5 | 1 |
| T20 | Squelette du projet, architecture en couches | — | 1,5 |
| T22 | HTTPS local + URL locale | BN2, BN3 | 0,5 |
| T23 | Gestion centralisée des erreurs + validation par l'OAS | BF25, BN4 | 1 |
| T24 | Authentification JWT + contrôle « propriétaire » | BF1 | 3 |
| T27 | Composant générique pagination / filtres / tri | BF20–BF23 | 1 |
| T30 | Users : CRUD | BF3, BF8, BF13 | 1,5 |
| T31 | Users : filtres | BF20 | 0,5 |
| T32 | Users : anonymisation RGPD | BN6 | 1,5 |
| T84 | Sécurité (en-têtes, CORS, rate limit `/auth`, revue OWASP) | BF1, BN3 | 1 |
| T93 | Coordination de la présentation PPT + export PDF | L4 | 1,5 |

### 2.2 Adrien

| ID | Tâche | Exigences | Estim. |
|---|---|---|---|
| T13 | Spécification OAS : `boats` + `logbook` | BN5 | 1,5 |
| T21 | Base de données : schéma, migrations, seed | BF2 | 2 |
| T25 | Dockerfile + docker compose | BN2 | 1 |
| T40 | Boats : CRUD | BF4, BF9, BF14 | 2 |
| T41 | Boats : règle « permis obligatoire » | BF27 | 0,5 |
| T42 | Boats : filtres + bounding box | BF21, BF24 | 1,5 |
| T43 | Boats : `GET /users/{id}/boats` | BF19 | 0,5 |
| T70 | Logbook : création du carnet + CRUD des pages | BF7, BF12, BF16, BF18 | 2 |
| T71 | Logbook : suppression multiple + liste des pages | BF12, BF19 | 1 |
| T82 | Performance : index, compression, cache HTTP | BN7 | 1,5 |
| T83 | Montée en charge : tests k6, pool de connexions | BN8 | 1,5 |
| T92 | Jeu de données de démonstration | recette | 1 |

### 2.3 Jean-Baptiste

| ID | Tâche | Exigences | Estim. |
|---|---|---|---|
| T14 | Spécification OAS : `trips` + `bookings` | BN5 | 1,5 |
| T15 | Consolidation et lint de la spécification OAS | BN5 | 1 |
| T26 | Intégration continue GitHub Actions | BN5 | 1 |
| T50 | Trips : CRUD + créneaux | BF5, BF10, BF15 | 3 |
| T51 | Trips : règle « bateau obligatoire » + capacité | BF26 | 0,5 |
| T52 | Trips : filtres | BF22 | 1 |
| T53 | Trips : `GET /users/{id}/trips` | BF19 | 0,5 |
| T60 | Bookings : CRUD + places + prix | BF6, BF11, BF17 | 2,5 |
| T61 | Bookings : filtres | BF23 | 1 |
| T62 | Bookings : `GET /users/{id}/bookings` | BF19 | 0,5 |
| T90 | Documentation API (Swagger UI / Redoc) + README | L3 | 1,5 |
| T91 | Consolidation des scénarios de recette client | recette | 2 |

### 2.4 Tâches communes (tous)

| ID | Tâche |
|---|---|
| T01 | Analyse du sujet et cahier des charges |
| T03 | Choix de la stack technique |
| T05 | Validation du modèle de données |
| T80 / T81 | Tests unitaires et d'intégration de **ses propres** ressources |
| T91 | Rédaction des scénarios de recette de **ses propres** BF (JB consolide) |
| T93 | Diapositives de **sa propre** partie |
| T94 | Répétitions de la soutenance |
| T95 | Devoirs Moodle (×4) |
| — | Relecture de code (rotation ci-dessous) |

---

## 3. Couverture des exigences par membre

| Exigence | Quentin | Adrien | JB |
|---|:---:|:---:|:---:|
| BF1 Authentification | ● | | |
| BF2 Ressources | ● | ● | ● |
| BF3, BF8, BF13, BF20 Utilisateurs | ● | | |
| BF4, BF9, BF14, BF21, BF24, BF27 Bateaux | | ● | |
| BF5, BF10, BF15, BF22, BF26 Sorties | | | ● |
| BF6, BF11, BF17, BF23 Réservations | | | ● |
| BF7, BF12, BF16, BF18 Carnet de pêche | | ● | |
| BF19 Listes d'un utilisateur | | ● (bateaux, carnet) | ● (sorties, réservations) |
| BF25 Codes d'erreurs | ● (cadre) | ● (ses codes) | ● (ses codes) |
| BN1 Versioning, BN4 JSON | ● | | |
| BN2 URL locale | ● (HTTPS) | ● (Docker) | |
| BN3 HTTPS | ● | | |
| BN5 OAS 3.2 | ● (users) | ● (boats, logbook) | ● (trips, bookings + consolidation) |
| BN6 RGPD | ● | | |
| BN7 Performance | | ● | |
| BN8 Montée en charge | | ● | |

---

## 4. Dépendances et planning

**Chemin critique** : socle → authentification → bateaux → sorties → réservations → recette.
Pour ne pas se bloquer, chacun code **contre la spécification OAS** et les **données de seed** dès qu'elles existent.

| Période | Quentin | Adrien | Jean-Baptiste |
|---|---|---|---|
| 20/11 → 06/12/2026 | CDC, questions, dépôt, conventions, codes d'erreurs | CDC, choix de la stack, modèle de données | CDC, choix de la stack, modèle de données |
| 01/12 → 20/12/2026 | OAS `auth` + `users` | OAS `boats` + `logbook` | OAS `trips` + `bookings`, consolidation et lint OAS |
| 07/12/2026 → 10/01/2027 | Socle, HTTPS, erreurs, pagination | BDD, migrations, seed, Docker | Intégration continue |
| 04/01 → 17/01/2027 | **Authentification JWT** | — | — |
| 11/01 → 01/02/2027 | Users CRUD et filtres | **Boats CRUD, BF27, bounding box** | — |
| 18/01 → 21/02/2027 | Anonymisation RGPD, sécurité | Carnet de pêche | **Trips (créneaux, BF26)** puis **Bookings (places, prix)** |
| 22/02 → 12/03/2027 | Présentation PPT | Performance, tests de charge, données de démo | Documentation API, scénarios de recette |
| 14/03/2027 | Gel du code | Gel du code | Gel du code |
| 15/03 → 18/03/2027 | Répétitions | Répétitions | Répétitions |
| **19/03/2027** | **Soutenance et rendu** | | |

Jalons : spécification OAS v1 figée le 20/12/2026 · socle + auth le 17/01/2027 · toutes les ressources le 21/02/2027.

---

## 5. Organisation au quotidien

- **Suivi** : tableau GitHub Projects (colonnes *À faire / En cours / En revue / Terminé*), une issue par tâche `Txx`.
- **Relecture croisée** : chaque PR est relue par un autre membre avant fusion (Quentin → JB → Adrien → Quentin).
- **Branches** : `main` protégée ; `feature/T40-boats-crud`, `fix/…` ; fusion uniquement par PR relue + CI verte.
- **Commits** : Conventional Commits (`feat(boats): add bounding box filter`).
- **Point d'équipe** : à chaque séance TD (avancement, blocages, prochaines tâches) + point court hebdomadaire hors séance.
- **Décisions** : tracées dans le [CDC §14](01-cahier-des-charges.md#14-décisions-techniques-à-prendre-en-équipe).
