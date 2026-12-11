# Cahier des charges — API « Fisher Fans » (FF)

> Projet de groupe M2 Info 2026-2027 — Formation Web Services (L. Pastorelli)
> Équipe : **Quentin**, **Adrien**, **Jean-Baptiste**
> Période : du **20/11/2026** au **19/03/2027** (rendu + soutenance)

---

## Sommaire

1. [Contexte et objectifs](#1-contexte-et-objectifs)
2. [Périmètre](#2-périmètre)
3. [Acteurs et cas d'utilisation](#3-acteurs-et-cas-dutilisation)
4. [Livrables, jalons et évaluation](#4-livrables-jalons-et-évaluation)
5. [Exigences fonctionnelles (BF)](#5-exigences-fonctionnelles-bf)
6. [Exigences non fonctionnelles (BN)](#6-exigences-non-fonctionnelles-bn)
7. [Dictionnaire des données](#7-dictionnaire-des-données)
8. [Conventions de l'API](#8-conventions-de-lapi)
9. [Catalogue des points de terminaison](#9-catalogue-des-points-de-terminaison)
10. [Catalogue des codes d'erreurs métiers (BF25)](#10-catalogue-des-codes-derreurs-métiers-bf25)
11. [Identification des tâches (WBS)](#11-identification-des-tâches-wbs)
12. [Définition de « terminé » et critères de recette](#12-définition-de-terminé-et-critères-de-recette)
13. [Risques](#13-risques)
14. [Décisions techniques à prendre en équipe](#14-décisions-techniques-à-prendre-en-équipe)

Documents liés :
- [02 — Diagramme de classes](02-diagrammes.md)
- [03 — Répartition des tâches et planning](03-repartition-des-taches.md)
- [04 — Questions à poser au client](04-questions.md)

---

## 1. Contexte et objectifs

**Fisher Fans** est une application mobile (fictive) présentée comme « le BlaBlaCar des pêcheurs en mer ».
Elle met en relation :

- des **passionnés** de pêche en mer ou de chasse sous-marine ;
- des **propriétaires de bateaux** (du kayak au yacht) ;
- des **professionnels** de la location de bateaux et des guides de pêche.

Fonctionnalités principales de l'application :

- partage de places sur un bateau pour des sorties pêche / chasse sous-marine ;
- location et réservation de bateau ;
- gestion d'un carnet de pêche.

**Notre mission** : concevoir et développer **à partir de zéro** les Web Services (API REST) de l'application,
avec une qualité suffisante pour être réellement déployée sur un serveur, en respectant le CDC et le délai.

Objectifs pédagogiques :

- appréhender les étapes du développement d'une API réseau (conception → spécification → implémentation → tests → documentation) ;
- appliquer les bonnes pratiques des API (REST, versioning, sécurité, erreurs, performance) ;
- travailler en équipe et respecter un délai de livraison.

## 2. Périmètre

| Dans le périmètre | Hors périmètre |
|---|---|
| API REST privée exposant 5 ressources : utilisateurs, bateaux, sorties pêche, réservations, carnets de pêche | Application mobile (client) |
| Authentification / autorisation des utilisateurs | Paiement en ligne (à confirmer, cf. questions) |
| Spécification OpenAPI 3.2 + documentation | Déploiement sur un serveur distant (URL locale uniquement — BN2) |
| Tests automatisés + scénarios de recette | Upload de fichiers images (les annexes ne mentionnent que des **URL**) — à confirmer |
| Conformité RGPD (anonymisation à la suppression) | Messagerie, notation, notifications push |

## 3. Acteurs et cas d'utilisation

| Acteur | Description |
|---|---|
| Visiteur | Personne non authentifiée : peut uniquement créer un compte et se connecter |
| Utilisateur particulier | Pêcheur : gère son profil, réserve des places, tient son carnet de pêche. S'il a un permis bateau, peut déclarer des bateaux et proposer des sorties |
| Utilisateur professionnel | Loueur ou guide de pêche (SIRET, RC) : mêmes droits + informations société |

```mermaid
flowchart LR
    V(["👤 Visiteur"])
    U(["👤 Utilisateur connecté"])
    P(["👤 Particulier"])
    PRO(["👤 Professionnel<br/>(loueur / guide)"])
    P -. "est un" .-> U
    PRO -. "est un" .-> U

    subgraph FF["API Fisher Fans /api/v1"]
        UC1(["S'inscrire — BF3"])
        UC2(["Se connecter — BF1"])
        UC3(["Gérer son profil — BF8, BF13"])
        UC4(["Rechercher des utilisateurs — BF20"])
        UC5(["Gérer ses bateaux — BF4, BF9, BF14, BF27"])
        UC6(["Rechercher des bateaux, zone géo — BF21, BF24"])
        UC7(["Gérer ses sorties — BF5, BF10, BF15, BF26"])
        UC8(["Rechercher des sorties — BF22"])
        UC9(["Gérer ses réservations — BF6, BF11, BF17, BF23"])
        UC10(["Tenir son carnet de pêche — BF7, BF12, BF16, BF18"])
        UC11(["Consulter ses listes — BF19"])
    end

    V --> UC1 & UC2
    U --> UC3 & UC4 & UC5 & UC6 & UC7 & UC8 & UC9 & UC10 & UC11
```

## 4. Livrables, jalons et évaluation

### 4.1 Livrables (dernier commit avant le 19/03/2027)

| # | Livrable | Format | Emplacement prévu |
|---|---|---|---|
| L1 | Dépôt GitHub unique : sources, documentation, tests | Git | ce dépôt |
| L2 | Spécification de l'API en **OAS 3.2** (version confirmée par le client) | `.yaml` | `openapi/openapi.yaml` |
| L3 | Documentation de l'API | Swagger UI / Redoc / HTML | `docs/api/` + endpoint `/api/v1/docs` |
| L4 | Présentation de soutenance (≥ 10 diapositives, plan sur Moodle) | PDF | `docs/soutenance/` |

### 4.2 Jalons

| Date | Jalon |
|---|---|
| 20/11/2026 | Lancement du projet |
| 8 séances TD de 3 h (dates Moodle) | Points d'avancement avec l'enseignant |
| 4 devoirs Moodle | À rendre pour la séance suivante (20 % de la note) |
| ~14/03/2027 | Gel du code (proposition interne) |
| **19/03/2027** | Rendu final + soutenance (30 min : 10 min PPT, 15 min recette client, 5 min questions) |

### 4.3 Évaluation (sur 20, coefficient 3)

| Élément | Points |
|---|---|
| Rendu des devoirs | 4 |
| Remise des livrables | 6 |
| Soutenance | 5 |
| Recette client | 5 |

> ⚠️ La **recette client** consiste à démontrer que l'API satisfait **l'ensemble** des besoins du CDC en jouant les scénarios de test préparés. Chaque BF/BN doit donc avoir au moins un scénario de recette associé.

## 5. Exigences fonctionnelles (BF)

Légende priorité : **P1** = indispensable au fonctionnement, **P2** = requis par le CDC, **P3** = règle métier / confort.

| ID | Exigence (CDC) | Interprétation / mise en œuvre proposée | Endpoint(s) | Prio |
|---|---|---|---|---|
| BF1 | API privée, accès par identification des utilisateurs | Authentification par email + mot de passe → jeton **JWT** (Bearer). Toutes les routes sauf inscription/connexion/doc exigent un jeton valide. Autorisation : seul le propriétaire modifie/supprime ses ressources | `POST /auth/login`, `POST /auth/refresh`, `POST /auth/logout` | P1 |
| BF2 | Exposer : utilisateurs, bateaux, sorties, réservations, carnets | 5 ressources REST (cf. §7 et §9) | — | P1 |
| BF3 | Créer un utilisateur | Inscription publique (mot de passe haché Argon2/bcrypt) | `POST /users` | P1 |
| BF4 | Créer un bateau | Propriétaire = utilisateur authentifié | `POST /boats` | P1 |
| BF5 | Créer une sortie pêche | Organisateur = utilisateur authentifié, avec liste de créneaux | `POST /trips` | P1 |
| BF6 | Créer une réservation | Contrôle des places restantes + calcul du prix total | `POST /bookings` | P1 |
| BF7 | Créer un carnet de pêche | Création du carnet de l'utilisateur (1 seul par utilisateur — confirmé par le client) | `POST /users/{userId}/logbook` | P1 |
| BF8 | Supprimer un utilisateur | Suppression **logique + anonymisation**, propagée aux données liées (cf. BN6) | `DELETE /users/{userId}` | P1 |
| BF9 | Supprimer un bateau | Les sorties à venir utilisant le bateau sont annulées, leurs réservations passent en `CANCELLED` | `DELETE /boats/{boatId}` | P2 |
| BF10 | Supprimer une sortie | Les réservations de la sortie passent en `CANCELLED` | `DELETE /trips/{tripId}` | P2 |
| BF11 | Supprimer une réservation | Libère les places | `DELETE /bookings/{bookingId}` | P2 |
| BF12 | Supprimer **des** pages du carnet | Unitaire + suppression multiple | `DELETE /users/{userId}/logbook/pages/{pageId}`, `DELETE /users/{userId}/logbook/pages?ids=…` | P2 |
| BF13 | Modifier un utilisateur | Mise à jour partielle | `PATCH /users/{userId}` | P2 |
| BF14 | Modifier un bateau | Mise à jour partielle | `PATCH /boats/{boatId}` | P2 |
| BF15 | Modifier une sortie | Mise à jour partielle (créneaux inclus) ; les réservations devenues incompatibles passent en `CANCELLED` | `PATCH /trips/{tripId}` | P2 |
| BF16 | Modifier une page du carnet | Mise à jour partielle d'une page à partir de son seul identifiant | `PATCH /logbook-pages/{pageId}` | P2 |
| BF17 | Modifier une réservation | Auteur : date, places (prix recalculé) ou annulation ; organisateur : confirmation ou annulation (statut `PENDING` → `CONFIRMED` / `CANCELLED`) | `PATCH /bookings/{bookingId}` | P2 |
| BF18 | Modifier une page donnée du carnet d'un utilisateur donné | Route distincte de BF16 (accès par utilisateur + page), confirmé par le client | `PATCH /users/{userId}/logbook/pages/{pageId}` | P2 |
| BF19 | Pour un utilisateur : ses bateaux, sorties, réservations, pages de carnet | Sous-ressources de lecture | `GET /users/{userId}/boats`, `/trips`, `/bookings`, `/logbook/pages` | P2 |
| BF20 | Liste d'utilisateurs filtrée sur **n'importe quel** sous-ensemble d'attributs | Query params par attribut, combinables (ET logique) + pagination + tri | `GET /users?city=…&status=…` | P2 |
| BF21 | Liste de bateaux filtrée | Idem + bornes min/max pour numériques, `equipments` multi-valeurs | `GET /boats?boatType=…&maxCapacityMin=…` | P2 |
| BF22 | Liste de sorties filtrée | Idem + filtre par date/créneau, prix min/max | `GET /trips?…` | P2 |
| BF23 | Liste de réservations filtrée | Idem | `GET /bookings?…` | P2 |
| BF24 | Bateaux dans une zone géographique (bounding box lat/long) | Filtre sur lat/long du port d'attache ; index géographique | `GET /boats?bbox=latMin,lonMin,latMax,lonMax` | P2 |
| BF25 | Codes d'erreurs métiers | Format **RFC 9457 (Problem Details)** + champ `code` métier (cf. §10) | toutes | P1 |
| BF26 | Interdire la création d'une sortie aux utilisateurs sans bateau | Vérifie que l'utilisateur possède ≥ 1 bateau → `403 FF-TRIP-001` ; le bateau de la sortie peut appartenir à un autre utilisateur | `POST /trips` | P3 |
| BF27 | Interdire la création d'un bateau sans numéro de permis dans le profil | `403 FF-BOAT-001` | `POST /boats` | P3 |

## 6. Exigences non fonctionnelles (BN)

| ID | Exigence | Mise en œuvre proposée | Vérification |
|---|---|---|---|
| BN1 | API versionnée | Version dans l'URL : `/api/v1/...` ; `info.version` dans l'OAS ; politique de dépréciation documentée | Toutes les routes préfixées `/api/v1` |
| BN2 | Adresse IP / URL locale | `https://localhost:8443/api/v1` (ou `https://api.fisherfans.local`) ; lancement via `docker compose up` | README d'installation |
| BN3 | Connexion sécurisée HTTPS | Certificat local (mkcert ou auto-signé) ; redirection HTTP→HTTPS ; en-tête HSTS | `curl -v https://…` lors de la recette |
| BN4 | Réponses JSON | `Content-Type: application/json` (et `application/problem+json` pour les erreurs) ; dates ISO 8601 ; camelCase | Tests d'intégration |
| BN5 | Décrite en OpenAPI 3.1 | Livrée en **OAS 3.2** (rétrocompatible, demandée par le client). Approche **design-first** : `openapi/openapi.yaml` écrit avant le code, lint (Spectral), validation des requêtes par le schéma | CI : lint OAS |
| BN6 | RGPD : anonymiser les données personnelles des comptes supprimés | Suppression logique (`deletedAt`) + écrasement des données personnelles (nom, prénom, email, téléphone, adresse, date de naissance, photo, n° permis, n° assurance…) ; révocation des jetons ; suppression **propagée** : carnet et bateaux supprimés, sorties à venir supprimées, réservations à venir annulées | Test : `DELETE` puis lecture en base |
| BN7 | Temps de réponse optimaux | Pagination obligatoire des listes, index BDD sur les champs filtrables, requêtes sans N+1, compression gzip, cache HTTP (`ETag`/`Cache-Control`) sur les lectures, cache applicatif éventuel | Objectif interne : p95 < 200 ms en local |
| BN8 | Montée en charge et pics de trafic | API **stateless** (JWT) → scalable horizontalement, pool de connexions BDD, rate limiting (429), tests de charge (k6) | Rapport de test de charge |

## 7. Dictionnaire des données

Les identifiants techniques sont des **UUID**. Les noms de champs de l'API sont en anglais (camelCase) ;
la correspondance avec les termes du CDC est donnée ci-dessous. Le diagramme de classes est dans [02-diagrammes.md](02-diagrammes.md).

### 7.1 Utilisateur — `User` (Annexe 1)

| Champ CDC | Champ API | Type | Contraintes |
|---|---|---|---|
| Nom | `lastName` | string | requis, 1–100 car. |
| Prénom | `firstName` | string | requis, 1–100 car. |
| Date de naissance | `birthDate` | date | requis, dans le passé (âge minimum à confirmer) |
| Email | `email` | string (email) | requis, **unique**, sert d'identifiant de connexion |
| Téléphone | `phone` | string | format E.164 (`+33612345678`) |
| Adresse | `address` | string | |
| Code postal | `postalCode` | string | |
| Ville | `city` | string | |
| Langues parlées | `spokenLanguages` | string[] | codes ISO 639-1 (`fr`, `en`…) |
| URL photo / avatar | `avatarUrl` | string (uri) | |
| N° permis bateau | `boatLicenseNumber` | string | `^[0-9]{8}$` — requis pour créer un bateau (BF27) |
| N° assurance | `insuranceNumber` | string | `^[A-Za-z0-9]{12}$` |
| Statut | `status` | enum | `INDIVIDUAL` (particulier) \| `PROFESSIONAL` (professionnel) |
| Nom de la société | `companyName` | string | requis si `PROFESSIONAL`, vide si `INDIVIDUAL` |
| Type d'activité | `activityType` | enum | `RENTAL` (location) \| `FISHING_GUIDE` (guide de pêche) — si `PROFESSIONAL` |
| N° SIRET | `siret` | string | `^[0-9]{14}$` (+ clé de Luhn) — si `PROFESSIONAL` |
| N° RC | `rcNumber` | string | format à confirmer — si `PROFESSIONAL` |
| *(technique)* | `password` | string | écriture seule, jamais renvoyé, ≥ 12 car. |
| Liste des bateaux | — | relation | `GET /users/{id}/boats` |
| Carnet de pêche | — | relation | `GET /users/{id}/logbook` |
| Liste des sorties | — | relation | `GET /users/{id}/trips` |
| Liste des réservations | — | relation | `GET /users/{id}/bookings` |

### 7.2 Bateau — `Boat` (Annexe 2)

| Champ CDC | Champ API | Type | Contraintes |
|---|---|---|---|
| Nom | `name` | string | requis |
| Description | `description` | string | |
| Marque | `brand` | string | |
| Année de fabrication | `manufactureYear` | integer | 1900 ≤ x ≤ année courante |
| URL photo | `photoUrl` | string (uri) | |
| Type de permis requis | `requiredLicense` | enum | `COASTAL` (côtier) \| `RIVER` (fluvial) |
| Type de bateau | `boatType` | enum | `OPEN` \| `CABIN` \| `CATAMARAN` \| `SAILBOAT` \| `JET_SKI` \| `CANOE` |
| Équipements | `equipments` | enum[] | `SONAR` (sondeur) \| `LIVE_WELL` (vivier) \| `LADDER` (échelle) \| `GPS` \| `ROD_HOLDER` (porte-cannes) \| `VHF_RADIO` |
| Montant de la caution (€) | `depositAmount` | number | ≥ 0, 2 décimales |
| Capacité maximum | `maxCapacity` | integer | ≥ 1 |
| Nombre de couchages | `berths` | integer | ≥ 0 |
| Port d'attache (ville) | `homePort` | string | requis |
| Latitude / Longitude | `latitude` / `longitude` | number | [-90 ; 90] / [-180 ; 180] |
| Type de motorisation | `engineType` | enum | `DIESEL` \| `PETROL` (essence) \| `NONE` |
| Puissance moteur (ch) | `enginePower` | integer | ≥ 0 ; = 0 si `NONE` |
| *(relation)* | `ownerId` | uuid | utilisateur authentifié à la création |

### 7.3 Sortie pêche — `Trip` (Annexe 3)

| Champ CDC | Champ API | Type | Contraintes |
|---|---|---|---|
| Titre | `title` | string | requis |
| Informations pratiques | `practicalInfo` | string | |
| Type de sortie | `tripType` | enum | `DAILY` (journalière) \| `RECURRING` (récurrente) |
| Type de tarif | `priceType` | enum | `GLOBAL` \| `PER_PERSON` |
| Listes des dates début/fin + heures départ/fin | `slots[]` | objet[] | `{ startDate, endDate, startTime, endTime }` — ≥ 1 créneau ; `DAILY` ⇒ 1 seul créneau (choix technique laissé à l'équipe) ; fin ≥ début |
| Nombre de passagers | `passengerCount` | integer | ≥ 1, ≤ `boat.maxCapacity` (confirmé) |
| Prix | `price` | number | ≥ 0, en euros |
| Utilisateur à l'origine | `organizerId` | uuid | utilisateur authentifié |
| Bateau utilisé | `boatId` | uuid | n'importe quel bateau ; l'organisateur doit toutefois posséder ≥ 1 bateau (BF26) |

> Choix de modélisation : plutôt que 4 listes parallèles (dates début, dates fin, heures départ, heures fin), on regroupe chaque occurrence dans un **créneau** (`TripSlot`), ce qui évite les incohérences de longueur entre listes.

### 7.4 Réservation — `Booking` (Annexe 4)

| Champ CDC | Champ API | Type | Contraintes |
|---|---|---|---|
| Sortie correspondante | `tripId` | uuid | requis, sortie existante |
| Date retenue | `date` | date | doit correspondre à un créneau de la sortie |
| Nombre de places réservées | `seats` | integer | ≥ 1, ≤ places restantes pour cette date |
| Prix total | `totalPrice` | number | **calculé** par l'API : `PER_PERSON` → `price × seats` ; `GLOBAL` → `price` |
| Utilisateur à l'origine | `userId` | uuid | utilisateur authentifié |
| *(ajout client)* Statut | `status` | enum | `PENDING` (en attente, à la création) \| `CONFIRMED` (confirmée par l'organisateur) \| `CANCELLED` (annulée) ; seules `PENDING` et `CONFIRMED` occupent des places |

### 7.5 Carnet de pêche — `Logbook` / `LogbookPage` (Annexe 5)

| Champ CDC | Champ API | Type | Contraintes |
|---|---|---|---|
| Nom du poisson | `fishName` | string | requis |
| URL photo du poisson | `fishPhotoUrl` | string (uri) | |
| Commentaire | `comment` | string | |
| Taille (cm) | `sizeCm` | number | > 0 |
| Poids (kg) | `weightKg` | number | > 0 |
| Lieu de pêche | `location` | string | (+ lat/long optionnels — à confirmer) |
| Date de pêche | `catchDate` | date | ≤ aujourd'hui |
| Poisson relâché ? | `released` | boolean | |
| Propriétaire du carnet | `ownerId` | uuid | via le carnet (`Logbook.ownerId`) |

## 8. Conventions de l'API

| Sujet | Convention |
|---|---|
| URL de base | `https://localhost:8443/api/v1` |
| Ressources | noms au pluriel, kebab-case, anglais : `/users`, `/boats`, `/trips`, `/bookings`, `/users/{userId}/logbook/pages` |
| Méthodes | `GET` lecture, `POST` création (201 + en-tête `Location`), `PATCH` modification partielle (200), `DELETE` suppression (204) |
| Format | JSON, camelCase, dates ISO 8601 (`2027-03-19`, `2027-03-19T14:00:00Z`), montants en euros (nombre décimal) |
| Authentification | `Authorization: Bearer <accessToken>` (JWT court, ~15 min) + refresh token (long, révocable) |
| Pagination | `?page=1&pageSize=20` (max 100) ; réponse `{ "data": [...], "meta": { "page", "pageSize", "totalItems", "totalPages" } }` |
| Filtres | un query param par attribut (égalité), suffixes `Min`/`Max` pour les bornes, valeurs multiples séparées par des virgules ; filtres combinés en ET |
| Tri | `?sort=price,-createdAt` (`-` = décroissant) |
| Erreurs | `application/problem+json` (RFC 9457) avec `code` métier (cf. §10) |
| Statuts HTTP | 200, 201, 204, 400, 401, 403, 404, 409, 410, 422, 429, 500 |
| Sécurité | HTTPS uniquement, en-têtes de sécurité, CORS restreint, limitation de débit sur `/auth/*` |

Exemple d'erreur :

```json
{
  "type": "https://localhost:8443/errors/boat-license-required",
  "title": "Numéro de permis bateau requis",
  "status": 403,
  "code": "FF-BOAT-001",
  "detail": "Vous devez renseigner un numéro de permis bateau dans votre profil avant de déclarer un bateau.",
  "instance": "/api/v1/boats"
}
```

## 9. Catalogue des points de terminaison

Préfixe commun : `/api/v1`. 🔓 = public, 🔒 = jeton requis, 👑 = propriétaire de la ressource uniquement.

| Méthode | Chemin | Accès | Exigences |
|---|---|---|---|
| POST | `/auth/login` | 🔓 | BF1 |
| POST | `/auth/refresh` | 🔓 (refresh token) | BF1 |
| POST | `/auth/logout` | 🔒 | BF1 |
| POST | `/users` | 🔓 | BF3 |
| GET | `/users` | 🔒 | BF20 |
| GET | `/users/{userId}` | 🔒 (profil complet pour le propriétaire, vue publique sinon) | BF2 |
| PATCH | `/users/{userId}` | 👑 | BF13 |
| DELETE | `/users/{userId}` | 👑 | BF8, BN6 |
| GET | `/users/{userId}/boats` | 🔒 | BF19 |
| GET | `/users/{userId}/trips` | 🔒 | BF19 |
| GET | `/users/{userId}/bookings` | 👑 | BF19 |
| POST | `/users/{userId}/logbook` | 👑 | BF7 |
| GET | `/users/{userId}/logbook` | 👑 | BF2 |
| GET | `/users/{userId}/logbook/pages` | 👑 | BF19 |
| POST | `/users/{userId}/logbook/pages` | 👑 | BF7 (ajout de page) |
| GET | `/users/{userId}/logbook/pages/{pageId}` | 👑 | BF2 |
| PATCH | `/users/{userId}/logbook/pages/{pageId}` | 👑 | BF18 |
| PATCH | `/logbook-pages/{pageId}` | 👑 | BF16 |
| DELETE | `/users/{userId}/logbook/pages/{pageId}` | 👑 | BF12 |
| DELETE | `/users/{userId}/logbook/pages?ids=…` | 👑 | BF12 (multiple) |
| POST | `/boats` | 🔒 | BF4, BF27 |
| GET | `/boats` | 🔒 | BF21, BF24 (`bbox`) |
| GET | `/boats/{boatId}` | 🔒 | BF2 |
| PATCH | `/boats/{boatId}` | 👑 | BF14 |
| DELETE | `/boats/{boatId}` | 👑 | BF9 |
| POST | `/trips` | 🔒 | BF5, BF26 |
| GET | `/trips` | 🔒 | BF22 |
| GET | `/trips/{tripId}` | 🔒 | BF2 |
| PATCH | `/trips/{tripId}` | 👑 | BF15 |
| DELETE | `/trips/{tripId}` | 👑 | BF10 |
| POST | `/bookings` | 🔒 | BF6 |
| GET | `/bookings` | 🔒 | BF23 |
| GET | `/bookings/{bookingId}` | 👑 (+ organisateur de la sortie) | BF2 |
| PATCH | `/bookings/{bookingId}` | 👑 (+ organisateur pour le statut) | BF17 |
| DELETE | `/bookings/{bookingId}` | 👑 | BF11 |
| GET | `/docs` , `/openapi.yaml` | 🔓 | BN5, L3 |
| GET | `/health` | 🔓 | supervision |

## 10. Catalogue des codes d'erreurs métiers (BF25)

| Code | Statut HTTP | Signification |
|---|---|---|
| `FF-GEN-001` | 400 | Corps ou paramètres invalides (validation de schéma) — détail par champ dans `errors[]` |
| `FF-GEN-002` | 404 | Ressource introuvable |
| `FF-GEN-003` | 400 | Filtre, tri ou pagination invalide |
| `FF-GEN-004` | 429 | Trop de requêtes (rate limiting) |
| `FF-GEN-005` | 500 | Erreur interne inattendue |
| `FF-AUTH-001` | 401 | Identifiants incorrects |
| `FF-AUTH-002` | 401 | Jeton absent, invalide ou expiré |
| `FF-AUTH-003` | 403 | Action réservée au propriétaire de la ressource |
| `FF-USER-001` | 409 | Email déjà utilisé |
| `FF-USER-002` | 422 | Champs professionnels manquants ou incohérents avec le statut |
| `FF-USER-003` | 410 | Compte supprimé (anonymisé) |
| `FF-BOAT-001` | 403 | Création de bateau interdite sans numéro de permis (**BF27**) |
| `FF-BOAT-002` | 400 | Bounding box invalide |
| `FF-TRIP-001` | 403 | Création de sortie interdite sans bateau (**BF26**) |
| `FF-TRIP-003` | 422 | Nombre de passagers supérieur à la capacité du bateau |
| `FF-TRIP-004` | 422 | Créneaux incohérents (fin avant début, type journalier avec plusieurs créneaux…) |
| `FF-BOOK-001` | 422 | Date choisie hors des créneaux de la sortie |
| `FF-BOOK-002` | 409 | Places restantes insuffisantes |
| `FF-BOOK-003` | 422 | Réservation de sa propre sortie interdite (à confirmer) |
| `FF-BOOK-004` | 422 | Changement de statut de réservation non autorisé |
| `FF-LOG-001` | 409 | Carnet de pêche déjà existant pour cet utilisateur |
| `FF-LOG-002` | 404 | Carnet de pêche inexistant (à créer d'abord) |

## 11. Identification des tâches (WBS)

Estimation en **jours-personne (j)**. La répartition détaillée est dans [03-repartition-des-taches.md](03-repartition-des-taches.md).

### Lot 0 — Cadrage et organisation

| ID | Tâche | Exigences | Dépend de | Estim. |
|---|---|---|---|---|
| T01 | Analyse du sujet, rédaction du cahier des charges (ce document) | toutes | — | 1 |
| T02 | Envoi des questions au client et intégration des réponses | — | T01 | 0,5 |
| T03 | Choix de la stack technique (langage, framework, BDD, ORM, tests) | — | T01 | 0,5 |
| T04 | Initialisation du dépôt GitHub, conventions (branches, commits, PR, revue), tableau GitHub Projects | L1 | T03 | 0,5 |
| T05 | Modélisation des données (diagramme de classes) | BF2 | T01 | 1 |

### Lot 1 — Conception de l'API (design-first)

| ID | Tâche | Exigences | Dépend de | Estim. |
|---|---|---|---|---|
| T10 | Conventions REST (versioning, pagination, filtres, tri, formats) | BN1, BN4 | T05 | 1 |
| T11 | Catalogue des codes d'erreurs métiers + schéma Problem Details | BF25 | T10 | 0,5 |
| T12 | Spécification OAS 3.2 : `auth` + `users` | BN5, BF1, BF3, BF8, BF13, BF20 | T10 | 1 |
| T13 | Spécification OAS 3.2 : `boats` + `logbook` | BN5, BF4, BF7, BF9, BF12, BF14, BF16, BF18, BF21, BF24 | T10 | 1,5 |
| T14 | Spécification OAS 3.2 : `trips` + `bookings` | BN5, BF5, BF6, BF10, BF11, BF15, BF17, BF22, BF23 | T10 | 1,5 |
| T15 | Consolidation et lint de la spécification (Spectral), exemples | BN5 | T12–T14 | 1 |

### Lot 2 — Socle technique

| ID | Tâche | Exigences | Dépend de | Estim. |
|---|---|---|---|---|
| T20 | Squelette du projet, architecture en couches, configuration par environnement | — | T03 | 1,5 |
| T21 | Base de données : schéma, migrations, données de test (seed) | BF2 | T05, T20 | 2 |
| T22 | HTTPS local (certificat) + URL locale | BN2, BN3 | T20 | 0,5 |
| T23 | Gestion centralisée des erreurs + validation des requêtes par le schéma OAS | BF25, BN4 | T11, T20 | 1 |
| T24 | Authentification (login, JWT, refresh, logout, hachage) + contrôle « propriétaire » | BF1 | T20, T21 | 3 |
| T25 | Conteneurisation (Dockerfile + docker compose : API + BDD) | BN2 | T20 | 1 |
| T26 | Intégration continue GitHub Actions (lint, tests, lint OAS) | BN5 | T20 | 1 |
| T27 | Composant générique pagination / filtres / tri | BF20–BF23, BN7 | T10, T20 | 1 |

### Lot 3 — Ressources métier

| ID | Tâche | Exigences | Dépend de | Estim. |
|---|---|---|---|---|
| T30 | Users : CRUD (inscription, lecture, modification, suppression) | BF3, BF8, BF13 | T24 | 1,5 |
| T31 | Users : filtres et recherche | BF20 | T27, T30 | 0,5 |
| T32 | Users : anonymisation RGPD à la suppression | BN6, BF8 | T30 | 1,5 |
| T40 | Boats : CRUD | BF4, BF9, BF14 | T24 | 2 |
| T41 | Boats : règle « permis obligatoire » | BF27 | T40 | 0,5 |
| T42 | Boats : filtres + recherche par bounding box (index géo) | BF21, BF24 | T27, T40 | 1,5 |
| T43 | Boats : `GET /users/{id}/boats` | BF19 | T40 | 0,5 |
| T50 | Trips : CRUD + créneaux | BF5, BF10, BF15 | T40 | 3 |
| T51 | Trips : règle « bateau obligatoire » + capacité | BF26 | T50 | 0,5 |
| T52 | Trips : filtres (dont dates/créneaux) | BF22 | T27, T50 | 1 |
| T53 | Trips : `GET /users/{id}/trips` | BF19 | T50 | 0,5 |
| T60 | Bookings : CRUD + statut + places restantes + calcul du prix (transaction) | BF6, BF11, BF17 | T50 | 2,5 |
| T61 | Bookings : filtres | BF23 | T27, T60 | 1 |
| T62 | Bookings : `GET /users/{id}/bookings` | BF19 | T60 | 0,5 |
| T70 | Logbook : création du carnet + CRUD des pages | BF7, BF12, BF16, BF18 | T24 | 2 |
| T71 | Logbook : suppression multiple + `GET /users/{id}/logbook/pages` | BF12, BF19 | T70 | 1 |

### Lot 4 — Qualité et exigences non fonctionnelles

| ID | Tâche | Exigences | Dépend de | Estim. |
|---|---|---|---|---|
| T80 | Tests unitaires des services (chacun sur ses ressources) | toutes | Lot 3 | continu |
| T81 | Tests d'intégration des endpoints (chacun sur ses ressources) | toutes | Lot 3 | continu |
| T82 | Performance : index, requêtes optimisées, compression, cache HTTP (ETag) | BN7 | Lot 3 | 1,5 |
| T83 | Montée en charge : tests de charge (k6), rate limiting, pool de connexions | BN8 | T82 | 1,5 |
| T84 | Sécurité : en-têtes, CORS, limitation `/auth`, revue OWASP API Top 10 | BF1, BN3 | T24 | 1 |

### Lot 5 — Livrables et soutenance

| ID | Tâche | Exigences | Dépend de | Estim. |
|---|---|---|---|---|
| T90 | Documentation API (Swagger UI / Redoc générée depuis l'OAS) + README d'installation | L3, BN5 | T15 | 1,5 |
| T91 | Scénarios de recette client (collection Postman/Bruno couvrant BF1–BF27 et BN1–BN8) | recette | Lot 3 | 2 |
| T92 | Jeu de données de démonstration réaliste | recette | T21 | 1 |
| T93 | Présentation (≥ 10 diapos, plan Moodle) + export PDF | L4 | Lot 3 | 1,5 |
| T94 | Répétition de la soutenance (chrono 30 min) | soutenance | T91, T93 | 0,5 × 3 |
| T95 | Devoirs Moodle (×4) | devoirs | — | partagé |

## 12. Définition de « terminé » et critères de recette

Une tâche est **terminée** lorsque :

- le comportement est conforme à la spécification OAS (même chemin, mêmes schémas, mêmes codes d'erreur) ;
- les tests unitaires et d'intégration associés passent en CI ;
- le code a été relu et approuvé par **un autre membre** via une Pull Request ;
- le scénario de recette correspondant est ajouté à la collection de recette ;
- la documentation (README / OAS) est à jour.

Critères de recette globaux :

- chaque BF et BN est couverte par **au moins un scénario** rejouable devant le client ;
- l'API démarre sur une machine vierge avec une seule commande documentée ;
- toutes les réponses sont en JSON, servies en HTTPS, sous `/api/v1`.

## 13. Risques

| Risque | Impact | Parade |
|---|---|---|
| Ambiguïtés du CDC (carnets, sorties récurrentes, location) | Rework tardif | Questions envoyées tôt ([04-questions.md](04-questions.md)), décisions tracées |
| Dépendances en chaîne (Users → Boats → Trips → Bookings) | Blocage d'un membre | Spec OAS d'abord, données de seed, développement en parallèle sur contrats |
| Période des fêtes / examens | Retard | Marge de 2 semaines avant la soutenance, gel du code ~14/03 |
| Divergence spec ↔ code | Perte de points (livrables, recette) | Validation automatique des requêtes par l'OAS + lint en CI |
| Certificat HTTPS non reconnu le jour J | Démo ratée | Procédure documentée, test sur la machine de démo la veille |

## 14. Décisions techniques à prendre en équipe

| # | Décision | Proposition | Statut |
|---|---|---|---|
| D1 | Langage / framework | **Effect** (TypeScript, `@effect/platform` HttpApi) — cf. [05-choix-framework.md](05-choix-framework.md) | ✅ |
| D2 | Base de données | PostgreSQL (+ PostGIS pour BF24), via `@effect/sql-pg` | ⏳ |
| D3 | Approche de spécification | Design-first (OAS écrite avant le code) | ⏳ |
| D4 | Langue des identifiants | Anglais pour le code et l'API, français pour la documentation | ⏳ |
| D5 | Stratégie Git | `main` protégée, branches `feature/<ID>-<sujet>`, PR + 1 relecture, Conventional Commits | ⏳ |
| D6 | Outil de recette | Bruno ou Postman (collection versionnée dans le dépôt) | ⏳ |
| D7 | Chef de projet | À désigner (conseillé par le sujet) | ⏳ |
