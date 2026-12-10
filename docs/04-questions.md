# Questions à poser au client

> Points flous ou ambigus du cahier des charges, à soumettre à l'enseignant (le « client ») lors de la prochaine séance.
> Pour chaque question : l'**hypothèse retenue par défaut** si nous n'obtenons pas de réponse, afin de ne pas bloquer le développement.
> Colonne « Réponse » à compléter au fur et à mesure.

Priorité : 🔴 bloquant pour la conception — 🟠 impacte une règle métier — 🟢 détail.

---

## 1. Sécurité, authentification et droits

| # | Prio | Question | Hypothèse par défaut | Réponse |
|---|---|---|---|---|
| Q1 | 🔴 | **BF1** — Quel mécanisme d'authentification est attendu (JWT, OAuth2, clé d'API, Basic Auth) ? | Email + mot de passe → JWT Bearer + refresh token |JWT |
| Q2 | 🔴 | **BF3** — La création d'un utilisateur est-elle publique (inscription libre) alors que l'API est privée (BF1) ? | `POST /users` est la seule route publique avec `/auth/login` | OUI|
| Q3 | 🔴 | Existe-t-il un rôle **administrateur** (modération, suppression de comptes tiers) ? | Non, chaque utilisateur ne gère que ses propres ressources |NON |
| Q4 | 🟠 | Un utilisateur peut-il consulter le **profil complet** d'un autre utilisateur (email, téléphone, adresse, n° de permis…) ou seulement une vue publique ? | Vue publique restreinte (nom, prénom, ville, langues, avatar, statut, société) |NON |
| Q5 | 🟠 | **BF20 / BF23** — Qui peut lister les utilisateurs et les réservations ? Tout utilisateur authentifié, ou seulement ses propres réservations / celles de ses sorties ? | Utilisateurs : tout utilisateur authentifié (vue publique). Réservations : les siennes + celles de ses sorties |Il a accès à tt ses réservations + les sorties |

## 2. Carnet de pêche

| # | Prio | Question | Hypothèse par défaut | Réponse |
|---|---|---|---|---|
| Q6 | 🔴 | **BF7** parle de « créer de **nouveaux carnets** » : un utilisateur peut-il avoir **plusieurs** carnets, ou un seul (Annexe 1 : « le carnet de pêche de l'utilisateur ») ? | Un seul carnet par utilisateur, créé explicitement |Un seul carnet (créer une entité) |
| Q7 | 🟠 | Le carnet a-t-il des attributs propres (nom, description, visibilité publique/privée) en plus de ses pages ? | Non, uniquement un propriétaire et des pages | non qu'un seul carnet|
| Q8 | 🟠 | Quelle est la différence entre **BF16** (« modifier une page du carnet ») et **BF18** (« modifier une page donnée du carnet d'un utilisateur donné ») ? Faut-il deux points d'accès différents ? | Un seul endpoint `PATCH /users/{userId}/logbook/pages/{pageId}` couvre les deux |Oui 2 routes différentes |
| Q9 | 🟢 | « Une page donnée » : identifiée par un **identifiant** technique ou par un **numéro de page** (ordre) ? | Identifiant technique (UUID) | |
| Q10 | 🟢 | **BF12** « supprimer **des** pages » : faut-il une suppression **multiple** en une seule requête ? | Oui : unitaire + `DELETE …/pages?ids=…` | |
| Q11 | 🟢 | Le « lieu de pêche » est-il un texte libre ou des coordonnées GPS ? | Texte libre + latitude/longitude optionnelles | |
| Q12 | 🟢 | Le carnet est-il privé (visible uniquement par son propriétaire) ? | Oui, privé | |

## 3. Sorties pêche

| # | Prio | Question | Hypothèse par défaut | Réponse |
|---|---|---|---|---|
| Q13 | 🔴 | Comment interpréter « **liste** des dates de début/fin et **liste** des heures de départ/fin » ? Une sortie **journalière** n'a-t-elle qu'une seule date ? Une sortie **récurrente** est-elle décrite par une liste explicite de dates ou par une règle (ex. « tous les samedis ») ? | Liste explicite de créneaux `{startDate, endDate, startTime, endTime}` ; `DAILY` = 1 créneau, `RECURRING` = n créneaux |à nous d'établir un réponse technique |
| Q14 | 🟠 | Le « nombre de passagers » est-il le **nombre de places proposées** ? Doit-il être ≤ à la capacité maximale du bateau (le skipper compte-t-il) ? | Places proposées, ≤ `maxCapacity` du bateau | OUI|
| Q15 | 🟠 | **BF26** — Le bateau utilisé pour la sortie doit-il obligatoirement **appartenir** à l'organisateur ? | Oui |NON |
| Q16 | 🟠 | Le **type de permis requis** par le bateau (côtier / fluvial) doit-il être cohérent avec le permis de l'organisateur ? Le profil utilisateur ne stocke qu'un numéro, pas un type. | Pas de contrôle (le type de permis n'est pas dans le profil) | Pas de vérification|
| Q17 | 🟠 | **BF10 / BF15** — Que faire si l'on supprime ou modifie une sortie qui a **déjà des réservations** ? (refus, annulation en cascade, notification ?) | Suppression refusée (409) ; modification autorisée sauf sur les créneaux/places réservés | j'annule les réservations|
| Q18 | 🟢 | Une sortie passée reste-t-elle visible dans les recherches (BF22) ? | Visible, mais filtrable par date (`dateFrom`) | |

## 4. Réservations et location

| # | Prio | Question | Hypothèse par défaut | Réponse |
|---|---|---|---|---|
| Q19 | 🔴 | La présentation cite la « **location et réservation de bateau** », mais l'Annexe 4 lie une réservation à une **sortie**. La location d'un bateau seul (sans sortie) est-elle à gérer ? Si oui, est-ce une sortie particulière ou une ressource distincte ? | Pas de ressource « location » : un loueur publie une sortie dont il est l'organisateur |Tout doit être rattaché à une sortie |
| Q20 | 🟠 | Le **prix total** est-il calculé par l'API ou fourni par le client ? Pour un tarif **global**, le prix est-il dû en entier quel que soit le nombre de places réservées ? | Calculé par l'API : `PER_PERSON` → prix × places ; `GLOBAL` → prix |l'api calcul le prix |
| Q21 | 🟠 | L'API doit-elle **contrôler les places restantes** (somme des réservations ≤ nombre de passagers, par date) ? | Oui, par date de créneau | Oui |
| Q22 | 🟠 | Une réservation a-t-elle un **statut** (en attente, confirmée par l'organisateur, annulée) ? | Non, une réservation créée est confirmée ; l'annulation = suppression | ajouté un statut|
| Q23 | 🟢 | Un organisateur peut-il réserver sa propre sortie ? | Non (`FF-BOOK-003`) | |
| Q24 | 🟢 | Le paiement et la caution du bateau sont-ils hors périmètre ? | Oui, hors périmètre | |

## 5. Utilisateurs et bateaux

| # | Prio | Question | Hypothèse par défaut | Réponse |
|---|---|---|---|---|
| Q25 | 🟠 | Quels champs de l'utilisateur sont **obligatoires** à l'inscription ? | Nom, prénom, date de naissance, email, mot de passe, statut ; champs société si professionnel |  Nom, prénom, date de naissance, email, mot de passe, statut ; champs société si professionnel |
| Q26 | 🟢 | Format attendu du **numéro RC** (registre du commerce, ex. « RCS Nice 123 456 789 ») ? Faut-il valider le SIRET (clé de Luhn) ? | Texte libre pour le RC ; SIRET = 14 chiffres + Luhn | |
| Q27 | 🟢 | Le type d'activité professionnelle peut-il être **multiple** (loueur **et** guide) ? | Non, une seule valeur | |
| Q28 | 🟢 | Format des **langues parlées** (codes ISO, libellés libres) ? | Codes ISO 639-1 | |
| Q29 | 🟢 | Âge minimum pour s'inscrire / réserver ? | 18 ans | |
| Q30 | 🟠 | **BF9** — Que faire à la suppression d'un bateau utilisé par des sorties à venir ? | Refus (409) tant que des sorties futures existent | annule les sorties |
| Q31 | 🟢 | Les photos (avatar, bateau, poisson) sont-elles de simples **URL** ou faut-il un endpoint d'**upload** ? | Simples URL (conformément aux annexes) | |
| Q32 | 🟢 | **BF24** — La bounding box porte-t-elle sur les coordonnées du **port d'attache** ? Quel format de paramètres est attendu ? | Oui ; `bbox=latMin,lonMin,latMax,lonMax` | |
| Q33 | 🟢 | **BF20–BF23** « sous-ensemble **quelconque** des caractéristiques » : faut-il gérer des opérateurs (plage de valeurs, recherche partielle sur le texte, OU logique) ou seulement l'égalité combinée en ET ? | Égalité + bornes min/max sur les nombres et dates + recherche partielle sur les textes, combinés en ET | |

## 6. RGPD

| # | Prio | Question | Hypothèse par défaut | Réponse |
|---|---|---|---|---|
| Q34 | 🔴 | **BN6** — Quelles données doivent être anonymisées, et que deviennent les **bateaux, sorties, réservations et carnet** d'un utilisateur supprimé ? (suppression, conservation anonymisée pour l'historique ?) | Données personnelles écrasées ; carnet supprimé ; bateaux et sorties futures supprimés ; réservations passées conservées rattachées au compte anonymisé |propager la suppression pour masquer les informations personelles |
| Q35 | 🟢 | L'anonymisation doit-elle être **immédiate** ou après un délai de rétractation ? | Immédiate | |

## 7. Exigences non fonctionnelles et livrables

| # | Prio | Question | Hypothèse par défaut | Réponse |
|---|---|---|---|---|
| Q36 | 🔴 | Une **technologie** (langage, framework, base de données) est-elle imposée ou recommandée ? | Libre choix | Libre choix|
| Q37 | 🟠 | **BN7 / BN8** — Existe-t-il des **objectifs chiffrés** (temps de réponse, requêtes/seconde) ? Faut-il démontrer la tenue en charge lors de la recette ? | p95 < 200 ms en local ; rapport de test de charge k6 fourni | NON|
| Q38 | 🟠 | **BN2 / BN3** — Un **certificat auto-signé** est-il accepté pour HTTPS ? Une exécution via **Docker** est-elle acceptée ? | Oui aux deux |  OUI|
| Q39 | 🟠 | **BN1** — Une stratégie de version particulière est-elle attendue (URL `/v1`, en-tête, media type) ? | Version dans l'URL `/api/v1` | Version dans l'URL `/api/v1`|
| Q40 | 🟢 | **BF25** — Un format particulier est-il attendu pour les codes d'erreurs métiers ? | RFC 9457 Problem Details + code `FF-<DOMAINE>-<NNN>` | |
| Q41 | 🟢 | La recette se fait-elle sur **nos machines** ou sur celle de l'enseignant ? Faut-il fournir un **jeu de données** de démonstration ? | Sur nos machines, avec données de démo | |
| Q42 | 🟢 | Les **4 devoirs Moodle** portent-ils sur des étapes du projet (ex. spécification OAS) ? Peuvent-ils être intégrés au dépôt ? | À vérifier sur Moodle | |
| Q43 | 🟢 | Un niveau de maturité REST particulier est-il attendu (liens **HATEOAS**) ? | Non (niveau 2 de Richardson) | |
| Q44 | 🟢 | Le dépôt GitHub doit-il être **public** ou privé (avec accès donné à l'enseignant) ? Quel compte inviter ? | Privé + invitation de l'enseignant | |

## 8. Questions issues de la rédaction de la spécification OAS (10/12/2026)

Points apparus en écrivant [`openapi/openapi.yaml`](../openapi/openapi.yaml).

| # | Prio | Question | Hypothèse par défaut | Réponse |
|---|---|---|---|---|
| Q45 | 🔴 | Le CDC (BN5) demande **OAS 3.1**, le devoir demande **OAS 3.2**. Quelle version faut-il livrer ? | `openapi: 3.2.0` (rétrocompatible avec 3.1) |OAS 3.2 |
| Q46 | 🟠 | Les règles **BF26 / BF27** (sortie sans bateau, bateau sans permis) doivent-elles répondre **403 Forbidden** ou **422 Unprocessable Content** ? | 403 + code métier `FF-TRIP-001` / `FF-BOAT-001` |générer des codes métier (HTTP) |
| Q47 | 🟠 | Une modification **complète** (`PUT`) est-elle attendue en plus de la modification partielle (`PATCH`) pour BF13–BF17 ? | `PATCH` uniquement |PATCH uniquement |
| Q48 | 🟠 | Format de **pagination** attendu : `page`/`pageSize`, `offset`/`limit` ou curseur ? L'enveloppe `{ data, meta }` convient-elle ? | `page`/`pageSize` + enveloppe `{ data, meta }` | pas de contrainte|
| Q49 | 🟠 | **BF20** — Peut-on filtrer les utilisateurs sur des données personnelles sensibles (email, téléphone, n° de permis, n° d'assurance) ? C'est « n'importe quel sous-ensemble », mais cela expose ces données (RGPD). | Filtres présents dans la spec ; à restreindre si le client le demande | On peut le faire|
| Q50 | 🟢 | Une sortie doit-elle renvoyer le **bateau complet** (objet imbriqué) ou seulement son identifiant `boatId` ? Idem pour la sortie dans une réservation. | Identifiants seulement | |
| Q51 | 🟢 | Faut-il exposer les **places restantes** par créneau dans la ressource sortie ? | Non (calculées à la réservation) | |
| Q52 | 🟢 | Les listes de **BF19** (`/users/{userId}/boats`, …) doivent-elles accepter les mêmes filtres que les listes globales ? | Pagination et tri seulement ; filtrer via `/boats?ownerId=…` | |
| Q53 | 🟢 | Des **exemples** (`examples`) seront-ils exigés dans la spécification du rendu final ? | Non pour le devoir ; à ajouter avant la recette | |
