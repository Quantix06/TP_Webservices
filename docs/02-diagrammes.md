# Diagrammes de conception — API Fisher Fans

> Tous les schémas sont écrits en [Mermaid](https://mermaid.js.org/) et s'affichent directement sur GitHub.
> Référence : [01-cahier-des-charges.md](01-cahier-des-charges.md).

## Sommaire

1. [Diagramme de classes (relations entre ressources)](#1-diagramme-de-classes-relations-entre-ressources)
2. [Modèle physique de données (ER)](#2-modèle-physique-de-données-er)
3. [Arborescence des ressources REST](#3-arborescence-des-ressources-rest)
4. [Architecture technique](#4-architecture-technique)
5. [Diagrammes de séquence](#5-diagrammes-de-séquence)
   - [5.1 Authentification et accès à une ressource protégée (BF1)](#51-authentification-et-accès-à-une-ressource-protégée-bf1)
   - [5.2 Création d'un bateau — règle du permis (BF4, BF27)](#52-création-dun-bateau--règle-du-permis-bf4-bf27)
   - [5.3 Création d'une sortie — règle du bateau (BF5, BF26)](#53-création-dune-sortie--règle-du-bateau-bf5-bf26)
   - [5.4 Création d'une réservation — places et prix (BF6)](#54-création-dune-réservation--places-et-prix-bf6)
   - [5.5 Recherche de bateaux par zone géographique (BF24)](#55-recherche-de-bateaux-par-zone-géographique-bf24)
   - [5.6 Suppression d'un utilisateur — anonymisation RGPD (BF8, BN6)](#56-suppression-dun-utilisateur--anonymisation-rgpd-bf8-bn6)
6. [Cycle de vie d'un compte utilisateur](#6-cycle-de-vie-dun-compte-utilisateur)
7. [Traitement d'une requête (pipeline)](#7-traitement-dune-requête-pipeline)

---

## 1. Diagramme de classes (relations entre ressources)

Les 5 ressources du CDC (BF2) : **User**, **Boat**, **Trip** (sortie pêche), **Booking** (réservation), **Logbook** (carnet de pêche) composé de **LogbookPage**.
`TripSlot` représente un créneau (date début/fin + heure départ/fin) d'une sortie.

```mermaid
classDiagram
    direction LR

    class User {
        +UUID id
        +String lastName
        +String firstName
        +Date birthDate
        +String email
        +String phone
        +String address
        +String postalCode
        +String city
        +List~String~ spokenLanguages
        +String avatarUrl
        +String boatLicenseNumber
        +String insuranceNumber
        +UserStatus status
        +String companyName
        +ActivityType activityType
        +String siret
        +String rcNumber
        -String passwordHash
        +DateTime createdAt
        +DateTime updatedAt
        +DateTime deletedAt
        +hasBoatLicense() bool
        +ownsAtLeastOneBoat() bool
        +isProfessional() bool
        +anonymize() void
    }

    class Boat {
        +UUID id
        +String name
        +String description
        +String brand
        +int manufactureYear
        +String photoUrl
        +LicenseType requiredLicense
        +BoatType boatType
        +Set~Equipment~ equipments
        +Decimal depositAmount
        +int maxCapacity
        +int berths
        +String homePort
        +Decimal latitude
        +Decimal longitude
        +EngineType engineType
        +int enginePower
        +DateTime createdAt
        +DateTime updatedAt
        +isInBoundingBox(latMin, lonMin, latMax, lonMax) bool
    }

    class Trip {
        +UUID id
        +String title
        +String practicalInfo
        +TripType tripType
        +PriceType priceType
        +int passengerCount
        +Decimal price
        +DateTime createdAt
        +DateTime updatedAt
        +remainingSeats(date) int
        +computePrice(seats) Decimal
    }

    class TripSlot {
        +UUID id
        +Date startDate
        +Date endDate
        +Time startTime
        +Time endTime
        +covers(date) bool
    }

    class Booking {
        +UUID id
        +Date date
        +int seats
        +Decimal totalPrice
        +DateTime createdAt
        +DateTime updatedAt
    }

    class Logbook {
        +UUID id
        +DateTime createdAt
    }

    class LogbookPage {
        +UUID id
        +String fishName
        +String fishPhotoUrl
        +String comment
        +Decimal sizeCm
        +Decimal weightKg
        +String location
        +Date catchDate
        +bool released
        +DateTime createdAt
        +DateTime updatedAt
    }

    class UserStatus {
        <<enumeration>>
        INDIVIDUAL
        PROFESSIONAL
    }
    class ActivityType {
        <<enumeration>>
        RENTAL
        FISHING_GUIDE
    }
    class LicenseType {
        <<enumeration>>
        COASTAL
        RIVER
    }
    class BoatType {
        <<enumeration>>
        OPEN
        CABIN
        CATAMARAN
        SAILBOAT
        JET_SKI
        CANOE
    }
    class Equipment {
        <<enumeration>>
        SONAR
        LIVE_WELL
        LADDER
        GPS
        ROD_HOLDER
        VHF_RADIO
    }
    class EngineType {
        <<enumeration>>
        DIESEL
        PETROL
        NONE
    }
    class TripType {
        <<enumeration>>
        DAILY
        RECURRING
    }
    class PriceType {
        <<enumeration>>
        GLOBAL
        PER_PERSON
    }

    User "1" --> "0..*" Boat : possède
    User "1" --> "0..*" Trip : organise
    User "1" --> "0..*" Booking : réserve
    User "1" --> "0..1" Logbook : tient
    Logbook "1" *-- "0..*" LogbookPage : contient
    Trip "0..*" --> "1" Boat : utilise
    Trip "1" *-- "1..*" TripSlot : se déroule sur
    Booking "0..*" --> "1" Trip : concerne

    User ..> UserStatus
    User ..> ActivityType
    Boat ..> LicenseType
    Boat ..> BoatType
    Boat ..> Equipment
    Boat ..> EngineType
    Trip ..> TripType
    Trip ..> PriceType
```

**Règles portées par le modèle**

| Règle | Où elle est vérifiée |
|---|---|
| BF27 — un utilisateur sans `boatLicenseNumber` ne peut pas créer de `Boat` | `BoatService.create()` via `User.hasBoatLicense()` |
| BF26 — un utilisateur sans bateau ne peut pas créer de `Trip` ; le `Boat` doit lui appartenir | `TripService.create()` via `User.ownsAtLeastOneBoat()` |
| `Trip.passengerCount ≤ Boat.maxCapacity` *(proposition)* | `TripService.create()/update()` |
| `Booking.date` couverte par un `TripSlot` de la sortie | `BookingService.create()` via `TripSlot.covers()` |
| Somme des `Booking.seats` pour une date ≤ `Trip.passengerCount` | `BookingService.create()` via `Trip.remainingSeats()` |
| `Booking.totalPrice` calculé par l'API | `Trip.computePrice(seats)` |
| Champs société obligatoires si `status = PROFESSIONAL` | validation `User` |
| BN6 — anonymisation à la suppression | `User.anonymize()` |

> **Cardinalité `User → Logbook` (0..1)** : hypothèse « un carnet par utilisateur ». Si le client confirme que plusieurs carnets sont possibles (BF7 parle de « nouveaux carnets »), passer en `0..*` et adapter les routes en `/users/{userId}/logbooks/{logbookId}/pages`.

---

## 2. Modèle physique de données (ER)

Modèle relationnel cible (ex. PostgreSQL). Les listes (`spokenLanguages`, `equipments`) sont normalisées en tables d'association
(alternative : colonnes tableau / JSONB).

```mermaid
erDiagram
    USERS ||--o{ BOATS : "possède"
    USERS ||--o{ TRIPS : "organise"
    USERS ||--o{ BOOKINGS : "réserve"
    USERS ||--o| LOGBOOKS : "tient"
    USERS ||--o{ USER_LANGUAGES : "parle"
    USERS ||--o{ REFRESH_TOKENS : "s'authentifie avec"
    LOGBOOKS ||--o{ LOGBOOK_PAGES : "contient"
    BOATS ||--o{ BOAT_EQUIPMENTS : "est équipé de"
    BOATS ||--o{ TRIPS : "sert à"
    TRIPS ||--|{ TRIP_SLOTS : "se déroule sur"
    TRIPS ||--o{ BOOKINGS : "fait l'objet de"

    USERS {
        uuid id PK
        varchar last_name
        varchar first_name
        date birth_date
        varchar email UK
        varchar phone
        varchar address
        varchar postal_code
        varchar city
        varchar avatar_url
        char8 boat_license_number "8 chiffres"
        char12 insurance_number "12 alphanum"
        varchar status "INDIVIDUAL ou PROFESSIONAL"
        varchar company_name "null si particulier"
        varchar activity_type "RENTAL ou FISHING_GUIDE"
        char14 siret
        varchar rc_number
        varchar password_hash
        timestamptz created_at
        timestamptz updated_at
        timestamptz deleted_at "RGPD"
    }

    USER_LANGUAGES {
        uuid user_id PK, FK
        char2 language_code PK "ISO 639-1"
    }

    REFRESH_TOKENS {
        uuid id PK
        uuid user_id FK
        varchar token_hash
        timestamptz expires_at
        timestamptz revoked_at
    }

    BOATS {
        uuid id PK
        uuid owner_id FK
        varchar name
        text description
        varchar brand
        smallint manufacture_year
        varchar photo_url
        varchar required_license "COASTAL ou RIVER"
        varchar boat_type
        numeric deposit_amount "euros"
        smallint max_capacity
        smallint berths
        varchar home_port
        numeric latitude "index"
        numeric longitude "index"
        varchar engine_type "DIESEL PETROL NONE"
        smallint engine_power "chevaux"
        timestamptz created_at
        timestamptz updated_at
    }

    BOAT_EQUIPMENTS {
        uuid boat_id PK, FK
        varchar equipment PK
    }

    TRIPS {
        uuid id PK
        uuid organizer_id FK
        uuid boat_id FK
        varchar title
        text practical_info
        varchar trip_type "DAILY ou RECURRING"
        varchar price_type "GLOBAL ou PER_PERSON"
        smallint passenger_count
        numeric price "euros"
        timestamptz created_at
        timestamptz updated_at
    }

    TRIP_SLOTS {
        uuid id PK
        uuid trip_id FK
        date start_date
        date end_date
        time start_time
        time end_time
    }

    BOOKINGS {
        uuid id PK
        uuid trip_id FK
        uuid user_id FK
        date booking_date
        smallint seats
        numeric total_price "calculé"
        timestamptz created_at
        timestamptz updated_at
    }

    LOGBOOKS {
        uuid id PK
        uuid owner_id FK, UK
        timestamptz created_at
    }

    LOGBOOK_PAGES {
        uuid id PK
        uuid logbook_id FK
        varchar fish_name
        varchar fish_photo_url
        text comment
        numeric size_cm
        numeric weight_kg
        varchar location
        date catch_date
        boolean released
        timestamptz created_at
        timestamptz updated_at
    }
```

**Index prévus (BN7)** : `users(email)`, `users(city)`, `boats(owner_id)`, `boats(latitude, longitude)` (ou index GiST PostGIS pour BF24),
`boats(boat_type)`, `trips(organizer_id)`, `trips(boat_id)`, `trip_slots(trip_id, start_date)`, `bookings(trip_id, booking_date)`,
`bookings(user_id)`, `logbook_pages(logbook_id, catch_date)`.

---

## 3. Arborescence des ressources REST

```mermaid
flowchart LR
    ROOT["/api/v1"]

    ROOT --> AUTH["/auth"]
    AUTH --> LOGIN["POST /login"]
    AUTH --> REFRESH["POST /refresh"]
    AUTH --> LOGOUT["POST /logout"]

    ROOT --> USERS["/users<br/>GET (BF20) · POST (BF3)"]
    USERS --> USER["/{userId}<br/>GET · PATCH (BF13) · DELETE (BF8)"]
    USER --> UB["/boats<br/>GET (BF19)"]
    USER --> UT["/trips<br/>GET (BF19)"]
    USER --> UBK["/bookings<br/>GET (BF19)"]
    USER --> ULOG["/logbook<br/>GET · POST (BF7)"]
    ULOG --> PAGES["/pages<br/>GET (BF19) · POST · DELETE ?ids= (BF12)"]
    PAGES --> PAGE["/{pageId}<br/>GET · PATCH (BF16, BF18) · DELETE (BF12)"]

    ROOT --> BOATS["/boats<br/>GET (BF21, BF24 ?bbox=) · POST (BF4, BF27)"]
    BOATS --> BOAT["/{boatId}<br/>GET · PATCH (BF14) · DELETE (BF9)"]

    ROOT --> TRIPS["/trips<br/>GET (BF22) · POST (BF5, BF26)"]
    TRIPS --> TRIP["/{tripId}<br/>GET · PATCH (BF15) · DELETE (BF10)"]

    ROOT --> BOOKINGS["/bookings<br/>GET (BF23) · POST (BF6)"]
    BOOKINGS --> BOOKING["/{bookingId}<br/>GET · PATCH (BF17) · DELETE (BF11)"]

    ROOT --> DOCS["/docs · /openapi.yaml<br/>(BN5)"]
    ROOT --> HEALTH["/health"]
```

---

## 4. Architecture technique

```mermaid
flowchart LR
    subgraph CLIENTS["Clients"]
        APP["📱 Application mobile<br/>Fisher Fans"]
        RECETTE["🧪 Collection de recette<br/>(Bruno / Postman)"]
        LOAD["📈 Tests de charge<br/>(k6)"]
    end

    subgraph HOST["Machine locale — docker compose (BN2)"]
        TLS["Terminaison TLS<br/>HTTPS :8443 (BN3)<br/>certificat local"]

        subgraph API["API Fisher Fans — /api/v1 (BN1)"]
            MW["Middlewares<br/>sécurité · CORS · rate limit (BN8)<br/>compression · logs"]
            AUTHN["Authentification JWT (BF1)"]
            VALID["Validation par le schéma OAS 3.1 (BN5)"]
            CTRL["Contrôleurs REST<br/>users · boats · trips · bookings · logbook"]
            SVC["Services métier<br/>BF26 · BF27 · places · prix · RGPD (BN6)"]
            REPO["Accès aux données<br/>ORM / repositories"]
            ERR["Gestionnaire d'erreurs<br/>Problem Details + codes FF (BF25)"]
        end

        DB[("Base de données<br/>PostgreSQL (+ PostGIS)")]
        CACHE[("Cache<br/>(optionnel, BN7)")]
        DOC["Swagger UI / Redoc<br/>/api/v1/docs"]
    end

    APP -- "HTTPS + JSON (BN4)" --> TLS
    RECETTE --> TLS
    LOAD --> TLS
    TLS --> MW --> AUTHN --> VALID --> CTRL --> SVC --> REPO --> DB
    SVC -.-> CACHE
    CTRL -.-> ERR
    SVC -.-> ERR
    TLS --> DOC
```

---

## 5. Diagrammes de séquence

### 5.1 Authentification et accès à une ressource protégée (BF1)

```mermaid
sequenceDiagram
    autonumber
    actor M as App mobile
    participant API as API FF /api/v1
    participant AUTH as AuthService
    participant DB as Base de données

    M->>API: POST /auth/login {email, password}
    API->>AUTH: authenticate(email, password)
    AUTH->>DB: SELECT user WHERE email = ? AND deleted_at IS NULL
    DB-->>AUTH: user + password_hash
    alt identifiants valides
        AUTH->>DB: INSERT refresh_token (haché)
        AUTH-->>API: accessToken (JWT ~15 min) + refreshToken
        API-->>M: 200 OK {accessToken, refreshToken, expiresIn}
    else identifiants invalides
        API-->>M: 401 problem+json code FF-AUTH-001
    end

    M->>API: GET /users/{id}/boats + Authorization Bearer JWT
    API->>API: vérifier signature et expiration du JWT
    alt jeton valide
        API->>DB: SELECT boats WHERE owner_id = {id}
        DB-->>API: liste paginée
        API-->>M: 200 OK {data, meta}
    else jeton absent ou expiré
        API-->>M: 401 problem+json code FF-AUTH-002
    end

    Note over M,API: À expiration de l'access token
    M->>API: POST /auth/refresh {refreshToken}
    API->>AUTH: rotate(refreshToken)
    AUTH->>DB: révoquer l'ancien, créer le nouveau
    API-->>M: 200 OK {accessToken, refreshToken}
```

### 5.2 Création d'un bateau — règle du permis (BF4, BF27)

```mermaid
sequenceDiagram
    autonumber
    actor M as App mobile
    participant API as BoatController
    participant V as Validateur OAS
    participant S as BoatService
    participant DB as Base de données

    M->>API: POST /api/v1/boats {name, boatType, latitude, ...}
    API->>V: valider le corps
    alt corps invalide
        V-->>M: 400 code FF-GEN-001 + errors par champ
    end
    API->>S: create(currentUser, boatDto)
    S->>DB: SELECT boat_license_number FROM users WHERE id = currentUser
    DB-->>S: user
    alt aucun numéro de permis dans le profil
        S-->>API: BoatLicenseRequiredError
        API-->>M: 403 code FF-BOAT-001
    else permis renseigné
        S->>DB: INSERT boat (owner_id = currentUser)
        S->>DB: INSERT boat_equipments
        DB-->>S: boat
        S-->>API: boat
        API-->>M: 201 Created + Location /api/v1/boats/{boatId}
    end
```

### 5.3 Création d'une sortie — règle du bateau (BF5, BF26)

```mermaid
sequenceDiagram
    autonumber
    actor M as App mobile
    participant API as TripController
    participant S as TripService
    participant DB as Base de données

    M->>API: POST /api/v1/trips {title, boatId, slots, passengerCount, price, ...}
    API->>S: create(currentUser, tripDto)
    S->>DB: COUNT boats WHERE owner_id = currentUser
    alt l'utilisateur ne possède aucun bateau
        S-->>API: BoatRequiredError
        API-->>M: 403 code FF-TRIP-001
    end
    S->>DB: SELECT boat WHERE id = boatId
    alt bateau inexistant
        API-->>M: 404 code FF-GEN-002
    else bateau d'un autre utilisateur
        API-->>M: 403 code FF-TRIP-002
    else passengerCount supérieur à maxCapacity
        API-->>M: 422 code FF-TRIP-003
    else créneaux incohérents
        API-->>M: 422 code FF-TRIP-004
    else tout est valide
        S->>DB: BEGIN
        S->>DB: INSERT trip
        S->>DB: INSERT trip_slots
        S->>DB: COMMIT
        API-->>M: 201 Created + Location /api/v1/trips/{tripId}
    end
```

### 5.4 Création d'une réservation — places et prix (BF6)

```mermaid
sequenceDiagram
    autonumber
    actor M as App mobile
    participant API as BookingController
    participant S as BookingService
    participant DB as Base de données

    M->>API: POST /api/v1/bookings {tripId, date, seats}
    API->>S: create(currentUser, bookingDto)
    S->>DB: BEGIN
    S->>DB: SELECT trip + slots WHERE id = tripId FOR UPDATE
    alt sortie inexistante
        API-->>M: 404 code FF-GEN-002
    else date hors des créneaux
        API-->>M: 422 code FF-BOOK-001
    else
        S->>DB: SUM(seats) FROM bookings WHERE trip_id AND booking_date = date
        DB-->>S: places déjà réservées
        alt places restantes insuffisantes
            S->>DB: ROLLBACK
            API-->>M: 409 code FF-BOOK-002
        else places suffisantes
            S->>S: totalPrice = PER_PERSON ? price x seats : price
            S->>DB: INSERT booking
            S->>DB: COMMIT
            API-->>M: 201 Created {id, tripId, date, seats, totalPrice}
        end
    end
```

> Le verrou `FOR UPDATE` sur la sortie évite la sur-réservation lorsque deux utilisateurs réservent simultanément les dernières places (pic de trafic, BN8).

### 5.5 Recherche de bateaux par zone géographique (BF24)

```mermaid
sequenceDiagram
    autonumber
    actor M as App mobile
    participant API as BoatController
    participant S as BoatService
    participant DB as Base de données

    M->>API: GET /api/v1/boats?bbox=43.0,6.8,43.8,7.6&boatType=CABIN&page=1&pageSize=20
    API->>API: parser bbox = latMin, lonMin, latMax, lonMax
    alt bbox mal formée ou latMin supérieur à latMax
        API-->>M: 400 code FF-BOAT-002
    else
        API->>S: search(filters, bbox, pagination)
        S->>DB: SELECT ... WHERE latitude BETWEEN latMin AND latMax AND longitude BETWEEN lonMin AND lonMax AND boat_type = CABIN LIMIT 20 OFFSET 0
        Note right of DB: index (latitude, longitude) ou GiST PostGIS
        DB-->>S: bateaux + total
        S-->>API: page de résultats
        API-->>M: 200 OK {data, meta} + ETag
    end
```

### 5.6 Suppression d'un utilisateur — anonymisation RGPD (BF8, BN6)

```mermaid
sequenceDiagram
    autonumber
    actor M as App mobile
    participant API as UserController
    participant S as UserService
    participant DB as Base de données

    M->>API: DELETE /api/v1/users/{userId}
    API->>API: vérifier que currentUser = userId (ou admin)
    alt autre utilisateur
        API-->>M: 403 code FF-AUTH-003
    else propriétaire du compte
        API->>S: delete(userId)
        S->>DB: BEGIN
        S->>DB: UPDATE users SET last_name, first_name, email, phone, address, birth_date, avatar_url, license, insurance, siret ... = valeurs anonymes, deleted_at = now()
        S->>DB: DELETE user_languages WHERE user_id
        S->>DB: UPDATE refresh_tokens SET revoked_at = now()
        S->>DB: traitement des bateaux, sorties futures et réservations (règle à confirmer)
        S->>DB: COMMIT
        API-->>M: 204 No Content
    end

    Note over M,DB: Toute lecture ultérieure de ce compte renvoie 410 code FF-USER-003
```

---

## 6. Cycle de vie d'un compte utilisateur

```mermaid
stateDiagram-v2
    state "Actif sans permis" as SansPermis
    state "Actif avec permis" as AvecPermis
    state "Propriétaire de bateau" as Armateur
    state "Anonymisé (RGPD)" as Anonymise

    [*] --> SansPermis : POST /users (BF3)
    [*] --> AvecPermis : POST /users avec boatLicenseNumber
    SansPermis --> AvecPermis : PATCH boatLicenseNumber (BF13)
    AvecPermis --> Armateur : POST /boats autorisé (BF27)
    Armateur --> Armateur : POST /trips autorisé (BF26)
    Armateur --> AvecPermis : DELETE dernier bateau (BF9)
    SansPermis --> Anonymise : DELETE /users/id (BN6)
    AvecPermis --> Anonymise : DELETE /users/id (BN6)
    Armateur --> Anonymise : DELETE /users/id (BN6)
    Anonymise --> [*]

    note right of SansPermis
        Statut INDIVIDUAL ou PROFESSIONAL
        indépendant de ces états
    end note
```

---

## 7. Traitement d'une requête (pipeline)

```mermaid
flowchart TD
    A["Requête HTTPS entrante"] --> B{"Route publique ?<br/>login, inscription, docs"}
    B -- non --> C{"JWT valide ?"}
    C -- non --> E401["401 FF-AUTH-002"]
    C -- oui --> D
    B -- oui --> D{"Rate limit OK ?"}
    D -- non --> E429["429 FF-GEN-004"]
    D -- oui --> F{"Requête conforme au schéma OAS ?"}
    F -- non --> E400["400 FF-GEN-001"]
    F -- oui --> G{"Ressource existante ?"}
    G -- non --> E404["404 FF-GEN-002"]
    G -- oui --> H{"Droits suffisants ?<br/>propriétaire"}
    H -- non --> E403["403 FF-AUTH-003"]
    H -- oui --> I{"Règles métier OK ?<br/>BF26, BF27, places..."}
    I -- non --> E4XX["403 / 409 / 422<br/>code FF métier"]
    I -- oui --> J["Traitement + persistance"]
    J --> K["2xx + JSON"]
```
