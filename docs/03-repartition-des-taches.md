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
| BN5 OAS 3.1 | ● (users) | ● (boats, logbook) | ● (trips, bookings + consolidation) |
| BN6 RGPD | ● | | |
| BN7 Performance | | ● | |
| BN8 Montée en charge | | ● | |

---

## 4. Relecture croisée des Pull Requests

Chaque PR est relue par **un autre membre** avant fusion dans `main` (rotation) :

```mermaid
flowchart LR
    Q["Quentin"] -- "relit les PR de" --> J["Jean-Baptiste"]
    J -- "relit les PR de" --> A["Adrien"]
    A -- "relit les PR de" --> Q
```

---

## 5. Dépendances entre tâches

Chemin critique : **socle → auth → bateaux → sorties → réservations → recette**.
Pour ne pas bloquer, chacun code **contre la spécification OAS** et les **données de seed** dès qu'elles existent.

```mermaid
flowchart LR
    subgraph L0["Lot 0 — Cadrage"]
        T01["T01 CDC"] --> T03["T03 Stack"]
        T01 --> T05["T05 Modèle de données"]
        T03 --> T04["T04 Dépôt GitHub"]
    end

    subgraph L1["Lot 1 — Conception"]
        T10["T10 Conventions REST"] --> T11["T11 Codes d'erreurs"]
        T10 --> T12["T12 OAS users"]
        T10 --> T13["T13 OAS boats + logbook"]
        T10 --> T14["T14 OAS trips + bookings"]
        T12 --> T15["T15 Consolidation OAS"]
        T13 --> T15
        T14 --> T15
    end

    subgraph L2["Lot 2 — Socle"]
        T20["T20 Squelette"] --> T21["T21 BDD"]
        T20 --> T22["T22 HTTPS"]
        T20 --> T23["T23 Erreurs + validation"]
        T20 --> T25["T25 Docker"]
        T20 --> T26["T26 CI"]
        T20 --> T27["T27 Pagination / filtres"]
        T21 --> T24["T24 Auth JWT"]
    end

    subgraph L3["Lot 3 — Ressources"]
        T30["T30-T32 Users + RGPD"]
        T40["T40-T43 Boats"]
        T70["T70-T71 Logbook"]
        T50["T50-T53 Trips"]
        T60["T60-T62 Bookings"]
    end

    subgraph L45["Lots 4 et 5 — Qualité et livrables"]
        T82["T82-T83 Perf et charge"]
        T90["T90 Doc API"]
        T91["T91 Recette"]
        T93["T93-T94 Soutenance"]
    end

    T05 --> T10
    T04 --> T20
    T05 --> T21
    T11 --> T23
    T24 --> T30
    T24 --> T40
    T24 --> T70
    T40 --> T50
    T50 --> T60
    T27 --> T30 & T40 & T50 & T60
    T15 --> T90
    T30 & T40 & T50 & T60 & T70 --> T82
    T30 & T40 & T50 & T60 & T70 --> T91
    T91 --> T93
```

---

## 6. Planning prévisionnel

Hypothèses : ~5 mois, 8 séances TD (dates sur Moodle), coupure des fêtes allégée, **gel du code le 14/03/2027**.

```mermaid
gantt
    title Projet Fisher Fans — planning prévisionnel
    dateFormat YYYY-MM-DD
    axisFormat %d/%m

    section Jalons
    Lancement du projet                 :milestone, j0, 2026-11-20, 0d
    Spécification OAS v1 figée          :milestone, j1, 2026-12-20, 0d
    Socle + auth opérationnels          :milestone, j2, 2027-01-17, 0d
    Toutes les ressources livrées       :milestone, j3, 2027-02-21, 0d
    Gel du code                         :milestone, j4, 2027-03-14, 0d
    Soutenance et rendu                 :crit, milestone, j5, 2027-03-19, 0d

    section Tous
    Cahier des charges et questions     :done, a1, 2026-11-20, 7d
    Choix de la stack et modèle         :a2, 2026-11-25, 7d
    Tests de ses ressources             :a3, 2027-01-11, 2027-03-07
    Répétitions de la soutenance        :a4, 2027-03-15, 2027-03-18

    section Quentin
    Dépôt, conventions, codes d'erreurs :q1, 2026-11-27, 2026-12-06
    OAS auth et users                   :q2, 2026-12-01, 2026-12-15
    Socle, HTTPS, erreurs, pagination   :q3, 2026-12-07, 2027-01-03
    Authentification JWT                :crit, q4, 2027-01-04, 2027-01-17
    Users CRUD et filtres               :q5, 2027-01-18, 2027-02-01
    Anonymisation RGPD                  :q6, 2027-02-01, 2027-02-14
    Sécurité OWASP                      :q7, 2027-02-15, 2027-02-24
    Présentation PPT                    :q8, 2027-03-01, 2027-03-14

    section Adrien
    OAS boats et logbook                :ad1, 2026-12-01, 2026-12-15
    BDD, migrations, seed               :ad2, 2026-12-07, 2027-01-03
    Docker compose                      :ad3, 2026-12-14, 2027-01-03
    Boats CRUD, BF27, bbox              :crit, ad4, 2027-01-11, 2027-02-01
    Carnet de pêche                     :ad5, 2027-02-01, 2027-02-21
    Performance et tests de charge      :ad6, 2027-02-22, 2027-03-08
    Données de démonstration            :ad7, 2027-03-01, 2027-03-10

    section Jean-Baptiste
    OAS trips et bookings               :jb1, 2026-12-01, 2026-12-15
    Consolidation et lint OAS           :jb2, 2026-12-14, 2026-12-20
    Intégration continue                :jb3, 2026-12-21, 2027-01-10
    Trips CRUD, créneaux, BF26          :crit, jb4, 2027-01-18, 2027-02-08
    Bookings, places, prix              :crit, jb5, 2027-02-08, 2027-02-21
    Documentation API                   :jb6, 2027-02-22, 2027-03-07
    Scénarios de recette                :jb7, 2027-02-22, 2027-03-12
```

---

## 7. Organisation au quotidien

- **Suivi** : tableau GitHub Projects (colonnes *À faire / En cours / En revue / Terminé*), une issue par tâche `Txx`.
- **Branches** : `main` protégée ; `feature/T40-boats-crud`, `fix/…` ; fusion uniquement par PR relue + CI verte.
- **Commits** : Conventional Commits (`feat(boats): add bounding box filter`).
- **Point d'équipe** : à chaque séance TD (avancement, blocages, prochaines tâches) + point court hebdomadaire hors séance.
- **Décisions** : tracées dans le [CDC §14](01-cahier-des-charges.md#14-décisions-techniques-à-prendre-en-équipe).
