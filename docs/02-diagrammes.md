# Diagramme de classes — API Fisher Fans

> Schéma écrit en [Mermaid](https://mermaid.js.org/), affiché directement par GitHub. Le diagramme de cas d'utilisation est dans le [CDC §3](01-cahier-des-charges.md#3-acteurs-et-cas-dutilisation).
> Référence : [01-cahier-des-charges.md](01-cahier-des-charges.md).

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
        +BookingStatus status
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
    class BookingStatus {
        <<enumeration>>
        PENDING
        CONFIRMED
        CANCELLED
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
    Booking ..> BookingStatus
```

**Règles portées par le modèle**

| Règle | Où elle est vérifiée |
|---|---|
| BF27 — un utilisateur sans `boatLicenseNumber` ne peut pas créer de `Boat` | `BoatService.create()` via `User.hasBoatLicense()` |
| BF26 — un utilisateur sans bateau ne peut pas créer de `Trip` (le `Boat` utilisé peut appartenir à un autre utilisateur) | `TripService.create()` via `User.ownsAtLeastOneBoat()` |
| `Trip.passengerCount ≤ Boat.maxCapacity` | `TripService.create()/update()` |
| `Booking.date` couverte par un `TripSlot` de la sortie | `BookingService.create()` via `TripSlot.covers()` |
| Somme des `Booking.seats` (`PENDING` + `CONFIRMED`) pour une date ≤ `Trip.passengerCount` | `BookingService.create()` via `Trip.remainingSeats()` |
| `Booking.totalPrice` calculé par l'API | `Trip.computePrice(seats)` |
| Champs société obligatoires si `status = PROFESSIONAL` | validation `User` |
| BN6 — anonymisation à la suppression, propagée aux bateaux, sorties, réservations et carnet | `User.anonymize()` |
| Suppression d'un `Boat` ou d'un `Trip` : réservations concernées passées en `CANCELLED` | `BoatService.delete()`, `TripService.delete()/update()` |
| `Booking.status` : créée `PENDING` ; l'organisateur confirme ou annule, l'auteur annule | `BookingService.update()` |

> **Cardinalité `User → Logbook` (0..1)** : un seul carnet par utilisateur, confirmé par le client.
