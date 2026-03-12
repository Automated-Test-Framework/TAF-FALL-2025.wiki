## Vue d'ensemble

Le module **Tests API** permet aux utilisateurs de tester n'importe quelle API REST directement depuis l'interface web TAF, **sans écrire de code**. L'utilisateur configure ses cas de test via un formulaire (méthode HTTP, URL, statut attendu, corps JSON, en-têtes), les exécute en un clic, et visualise les résultats (pass/fail) dans un tableau.

Les tests sont exécutés par le microservice **TestAPI** qui utilise la bibliothèque **Rest-Assured 5.5.0** pour effectuer les appels HTTP et les assertions de validation.

Ce module est développé par l'**Équipe 3** dans le cadre du **Projet #3 — Améliorer les tests d'API avec Rest-Assured**.

## Architecture

### Microservices

| Service | Rôle | Port hôte → interne |
|---------|------|---------------------|
| **frontend** | Interface Angular — construction et visualisation des tests | 4300 → 4200 |
| **backend** | API Spring Boot — authentification, routage vers les microservices | 8084 → 8080 |
| **testapi** | Exécution des tests d'API via **Rest-Assured** (timeout 10s configurable) | 8086 → 8082 |
| **mongodb** | Base de données (utilisateurs, rôles, projets, définitions de tests API) | 27017 |

Les services communiquent directement via les noms de service Docker Compose (pas de service discovery externe).

### Flux d'un test d'API

```
Frontend Angular        Backend (8084)              TestAPI (8086)               API cible
┌──────────────┐      ┌────────────────────┐      ┌──────────────────────┐      ┌──────────┐
│ Tableau de   │─POST→│ TestApiController  │─POST→│ TestRequestExecutor  │─HTTP→│ ex:      │
│ tests        │      │ /api/testapi/      │      │ (Rest-Assured)       │      │ jsonplace│
│              │←JSON─│ checkApi           │←JSON─│                      │←─────│ holder   │
└──────────────┘      └────────────────────┘      └──────────────────────┘      └──────────┘
```

**Rôle de chaque couche :**

1. **Frontend Angular** — L'utilisateur construit ses tests dans un tableau, lance l'exécution, et voit les résultats
2. **Backend** — Agit comme un **proxy transparent** : reçoit la requête JSON du frontend et la transmet telle quelle au microservice TestAPI via `HttpClient`
3. **TestAPI** — Le moteur d'exécution : utilise **Rest-Assured** pour appeler l'API cible, puis exécute les assertions (status code, corps JSON, en-têtes) et retourne le verdict
4. **API cible** — N'importe quelle API REST externe que l'utilisateur souhaite tester

## Utilisation — Interface Angular

### Page principale : Tableau de tests

Après connexion, la page **Tests API** affiche un tableau avec les colonnes suivantes :

| Colonne | Contenu |
|---------|---------|
| **#** | Numéro du test (auto-incrémenté) |
| **Méthode** | Méthode HTTP (GET, POST, PUT, DELETE) |
| **URL** | URL de l'API cible |
| **TDR attendu (ms)** | Temps de réponse attendu en ms (optionnel, configuré par l'utilisateur) |
| **TDR (ms)** | Temps de réponse mesuré (ms) — affiché après exécution (vert si ≤ seuil, rouge si dépassé) |
| **Statut attendu** | Code HTTP attendu |
| **Résultat** | Verdict : **vert** (pass) ou **rouge** (fail) avec tooltip d'erreurs, **spinner** pendant l'exécution |
| **Action** | Bouton de modification (crayon) et bouton de suppression |

**Barre d'actions :**
- **« Lancer les tests »** — exécute tous les tests du tableau en parallèle
- **Bouton +** — ouvre le formulaire d'ajout de test
- **Icône téléchargement** — exporte les définitions de tests en CSV
- **Import fichier** — charge des tests depuis un fichier CSV

<img alt="image" src="https://github.com/user-attachments/assets/199d5cba-3b1e-498b-938e-67f5027bec3d" />

### Formulaire d'ajout / modification de test

En cliquant sur **+** (ajout) ou sur l'icône **crayon** (modification), un dialogue s'ouvre avec les champs suivants. En mode modification, les champs sont pré-remplis avec les valeurs existantes :

| Champ | Type | Description |
|-------|------|-------------|
| **Méthode** | Dropdown | `GET`, `POST`, `PUT`, `DELETE` |
| **URL de l'API** | Texte | URL complète avec validation regex |
| **Headers** | Clé/valeur dynamique | En-têtes HTTP à envoyer (bouton + pour ajouter) |
| **Statut attendu** | Nombre | Code HTTP attendu (ex: `200`, `404`) |
| **Temps de réponse attendu (ms)** | Nombre | Temps max en millisecondes (optionnel) |
| **Sortie attendue** | Textarea | Corps JSON attendu dans la réponse |
| **En-têtes attendus** | Clé/valeur dynamique | En-têtes attendus dans la réponse |

<img width="30%" height="30%" alt="image" src="https://github.com/user-attachments/assets/a2e46675-9c43-4596-8500-99cf39a9be86" />
<img width="30%" height="30%" src="https://github.com/user-attachments/assets/fc2c3d94-43f9-41b5-8b1b-7d9f6c5fa7a6" />



### Lecture des résultats

Après l'exécution :
- **Vert** = toutes les assertions ont passé (`answer: true`)
- **Rouge** = au moins une assertion a échoué ; survolez pour voir le tooltip avec les messages d'erreur détaillés (préfixés par ❌)

<img width="30%" height="30%" alt="image" src="https://github.com/user-attachments/assets/64fafa06-7088-4be3-b7ff-5fada854fb28" />

### Import/Export CSV

Les définitions de tests peuvent être exportées et importées au format CSV pour faciliter le partage entre membres de l'équipe ou la réutilisation entre sessions.

> **Note :** Les résultats d'exécution sont conservés **en mémoire côté frontend uniquement**. Un rafraîchissement de la page réinitialise les résultats, mais les **définitions de tests sont persistées dans MongoDB** et rechargées automatiquement.

### Mode Gherkin (BDD)

Le **Mode Gherkin** offre une alternative au formulaire tableau classique. Il permet de rédiger les tests d'API en syntaxe [Gherkin](https://cucumber.io/docs/gherkin/) (Given/When/Then), le format standard BDD utilisé par Cucumber.

**Accès :** Cliquer sur le bouton **« Mode Gherkin »** en haut de la page Tests API. L'éditeur remplace le tableau avec une zone d'édition à coloration syntaxique en temps réel.

<img alt="image" src="https://github.com/user-attachments/assets/a151e4fe-1dff-4c53-b062-9f50e9a7507e" />


#### Syntaxe supportée

Chaque `Scenario` dans le fichier Gherkin est converti en **un test** dans le tableau.

```gherkin
Feature: API Tests

  Scenario: Vérifier GET endpoint
    Given the API method is "GET"
    And the API URL is "https://jsonplaceholder.typicode.com/posts/1"
    And the expected status code is 200
    And the header "Accept" is "application/json"
    And the expected output is '{"userId": 1, "id": 1}'
    And the expected header "Content-Type" is "application/json"
    And the response time is 5000
    When I execute the test
    Then the test should pass

  Scenario: Créer un post via POST
    Given the API method is "POST"
    And the API URL is "https://jsonplaceholder.typicode.com/posts"
    And the expected status code is 201
    And the header "Content-Type" is "application/json"
    And the input is '{"title": "foo", "body": "bar", "userId": 1}'
    When I execute the test
    Then the test should pass
```

#### Étapes reconnues

| Étape | Pattern | Exemple |
|-------|---------|---------|
| Méthode HTTP | `the API method is "METHOD"` | `Given the API method is "POST"` |
| URL de l'API | `the API URL is "URL"` | `And the API URL is "https://..."` |
| Code statut | `the expected status code is CODE` | `And the expected status code is 200` |
| En-tête requête | `the header "KEY" is "VALUE"` | `And the header "Accept" is "application/json"` |
| Corps requête | `the input is 'JSON'` | `And the input is '{"key": "val"}'` |
| Sortie attendue | `the expected output is 'JSON'` | `And the expected output is '{"id": 1}'` |
| En-tête réponse attendu | `the expected header "KEY" is "VALUE"` | `And the expected header "Content-Type" is "..."` |
| Temps de réponse max | `the response time is MS` | `And the response time is 5000` |
| Exécuter | `I execute the test` | `When I execute the test` |
| Résultat | `the test should pass` / `fail` | `Then the test should pass` |

#### Fonctions de l'éditeur

| Bouton | Action |
|--------|--------|
| **Exemple** | Charge un template Gherkin pré-rempli avec deux scénarios |
| **Importer** | Charge un fichier `.feature` depuis le disque |
| **Exporter** | Télécharge le contenu actuel en fichier `.feature` |
| **Aperçu** | Affiche un panneau latéral avec les tests détectés en temps réel |
| **Appliquer** | Convertit les scénarios en tests, les ajoute au tableau, et ferme l'éditeur |
| **Fermer** | Quitte le mode Gherkin sans appliquer les changements |

#### Conversion bidirectionnelle

La conversion est **bidirectionnelle** :
- **Tableau → Gherkin** : les tests existants dans le tableau sont automatiquement convertis en syntaxe Gherkin lorsqu'on entre en mode Gherkin
- **Gherkin → Tableau** : en cliquant « Appliquer », les scénarios Gherkin sont parsés et ajoutés aux tests existants du tableau

#### Implémentation technique

Le parsing Gherkin est réalisé **entièrement côté frontend** via un **parseur natif TypeScript** avec des expressions régulières. Aucune dépendance externe n'est requise et aucune modification backend n'est nécessaire. Les composants principaux :

- `GherkinParserService` — service Angular qui utilise des expressions régulières pour parser le texte Gherkin ligne par ligne, extraire les scénarios et remplir le modèle `TestExecution`. Supporte aussi la conversion inverse (tableau → Gherkin)
- `GherkinEditorComponent` — composant éditeur avec coloration syntaxique CSS (textarea transparent sur couche `<pre>` colorée), gestion du scroll synchronisé et support du Tab pour l'indentation

## Format des requêtes et réponses

### Exécution de test — `POST /api/testapi/checkApi`

```json
{
  "method": "GET",
  "apiUrl": "https://jsonplaceholder.typicode.com/posts/1",
  "statusCode": 200,
  "input": "",
  "expectedOutput": "{\"userId\": 1, \"id\": 1}",
  "headers": {
    "Accept": "application/json"
  }
}
```

| Champ | Type | Requis | Description |
|-------|------|--------|-------------|
| `method` | `String` | **Oui** | Méthode HTTP : `GET`, `POST`, `PUT`, `DELETE`, `PATCH`, `HEAD`, `OPTIONS` |
| `apiUrl` | `String` | **Oui** | URL complète de l'API cible à tester |
| `statusCode` | `int` | Non | Code HTTP attendu (ex: `200`, `201`, `404`) |
| `input` | `String` | Non | Corps de la requête à envoyer (pour POST/PUT) |
| `expectedOutput` | `String` | Non | Corps JSON attendu dans la réponse |
| `headers` | `Map<String, String>` | Non | En-têtes HTTP à inclure dans la requête |
| `expectedHeaders` | `Map<String, String>` | Non | En-têtes attendus dans la réponse |
| `responseTime` | `int` | Non | Temps de réponse maximum en millisecondes |

### Réponse

```json
{
  "answer": true,
  "statusCode": 200,
  "output": "{\n  \"userId\": 1,\n  \"id\": 1,\n  \"title\": \"...\"\n}",
  "fieldAnswer": {
    "userId": true,
    "id": true
  },
  "messages": [],
  "actualResponseTime": 142
}
```

| Champ | Type | Description |
|-------|------|-------------|
| `answer` | `boolean` | Résultat global : `true` = toutes les assertions passent |
| `statusCode` | `int` | Code HTTP réellement reçu de l'API cible |
| `output` | `String` | Corps de la réponse reçue (JSON formaté) |
| `fieldAnswer` | `JsonNode` | Comparaison champ par champ : `{"field1": true, "field2": false}` |
| `messages` | `List<String>` | Messages d'erreur détaillés (préfixe `❌`) |
| `actualResponseTime` | `long` | Temps de réponse réellement mesuré (millisecondes) |

**En cas d'erreur de connexion** (API cible injoignable) :

```json
{
  "answer": false,
  "statusCode": -1,
  "output": null,
  "fieldAnswer": null,
  "messages": ["❌ Impossible de joindre l'API cible à https://..."],
  "actualResponseTime": 0
}
```

**En cas de timeout** (API cible ne répond pas dans le délai configuré, par défaut 10 secondes) :

```json
{
  "answer": false,
  "statusCode": -1,
  "output": null,
  "fieldAnswer": null,
  "messages": ["⏱ Timeout : La requête vers https://... a dépassé le délai d'attente (10023 ms)"],
  "actualResponseTime": 10023
}
```

### Endpoint de développement — `GET /slow?delay=MS`

Simule une API lente pour tester le comportement timeout. Cet endpoint est isolé dans `SlowEndpointController` et n'est chargé que dans les profils Spring `dev`, `local` et `default` (pas en production).

| Paramètre | Type | Contrainte | Défaut |
|-----------|------|------------|--------|
| `delay` | int | 0–120 000 ms | 15 000 |

```bash
# Réponse après 3 secondes d'attente
curl "http://localhost:8086/microservice/testapi/slow?delay=3000"
# -> {"message":"Slow response after 3001 ms", "delay":3000, "elapsed":3001}

# Valeurs hors limites retournent 400
curl "http://localhost:8086/microservice/testapi/slow?delay=999999"
# -> 400 Bad Request
```

### Persistance des définitions — CRUD `/api/testapi/definitions`

Les définitions de tests sont persistées dans MongoDB et gérées via une API CRUD protégée par JWT. Chaque utilisateur ne voit que ses propres définitions (isolation par `username` extrait du token JWT).

| Méthode | Endpoint | Description |
|---------|----------|-------------|
| `GET` | `/api/testapi/definitions` | Lister toutes les définitions de l'utilisateur connecté |
| `POST` | `/api/testapi/definitions` | Créer une nouvelle définition |
| `PUT` | `/api/testapi/definitions/{id}` | Modifier une définition (403 si pas propriétaire) |
| `DELETE` | `/api/testapi/definitions/{id}` | Supprimer une définition (403 si pas propriétaire) |

**Schéma du document MongoDB (`api_test_definitions`) :**

```json
{
  "_id": "ObjectId(...)",
  "username": "equipe3",
  "method": "GET",
  "apiUrl": "https://jsonplaceholder.typicode.com/posts/1",
  "headers": { "Accept": "application/json" },
  "expectedHeaders": {},
  "input": "",
  "expectedOutput": "{\"userId\": 1}",
  "statusCode": 200,
  "responseTime": 5000,
  "createdAt": "2026-03-11T...",
  "updatedAt": "2026-03-11T..."
}
```

> **Note :** Ce schéma est un design préliminaire pour les besoins du module TestAPI. Il est prévu de l'harmoniser avec les collections des autres équipes (Selenium, Gatling) lors d'une phase de consolidation ultérieure.

## Assertions de validation

Le microservice TestAPI exécute **5 assertions** sur chaque test :

### 1. Code de statut HTTP

Compare le code attendu avec le code reçu.

| Attendu | Reçu | Résultat |
|---------|------|----------|
| `200` | `200` | ✅ Pass |
| `200` | `404` | ❌ Fail — `"Code de statut attendu: 200, reçu: 404"` |

### 2. Corps de la réponse (JSON)

Utilise le `JsonComparator` pour une **comparaison récursive champ par champ** entre le JSON attendu et le JSON reçu.

- Supporte les objets imbriqués et les tableaux
- Retourne un `fieldAnswer` avec `true`/`false` pour chaque champ
- Seuls les champs spécifiés dans `expectedOutput` sont vérifiés (les champs supplémentaires dans la réponse sont ignorés)

**Exemple :**

```
expectedOutput: {"userId": 1, "id": 5}
Réponse réelle: {"userId": 1, "id": 1, "title": "..."}

fieldAnswer: {"userId": true, "id": false}   → answer: false
```

### 3. En-têtes de réponse

Vérifie que chaque paire clé/valeur de `expectedHeaders` existe dans les en-têtes de la réponse.

### 4. Temps de réponse

Si `responseTime` est spécifié (> 0), le microservice vérifie que le temps de réponse mesuré ne dépasse pas la valeur attendue.

| Attendu | Mesuré | Résultat |
|---------|--------|----------|
| `5000` | `142` | ✅ Pass |
| `500` | `1200` | ❌ Fail — `"Temps de réponse dépassé: attendu < 500ms, reçu: 1200ms"` |

### 5. Timeout de connexion

Le système applique un **double timeout** sur la chaîne de requêtes :

| Couche | Valeur par défaut | Configurable via | Technologie |
|--------|-------------------|------------------|-------------|
| **testapi** (Rest-Assured → API cible) | **10 secondes** | `timeout.connection`, `timeout.socket` dans `testapi/application.yml` | Apache HttpClient via `TimeoutConfig` |
| **backend** (HttpClient → testapi) | **30 secondes** | `taf.app.testAPI_timeout` dans `backend/application.yml` | Java `HttpClient` dans `TestApiController` |

Le timeout du backend (30s) est volontairement plus long que celui de testapi (10s) : quand l'API cible dépasse 10s, testapi renvoie une réponse d'erreur au backend bien avant que ses 30s n'expirent.

| Scénario | Résultat |
|----------|----------|
| API cible répond en 2s | ✅ Test exécuté normalement |
| API cible ne répond pas après 10s | ❌ Fail — `"⏱ Timeout : La requête vers https://... a dépassé le délai d'attente (10023 ms)"` |

## Exemple complet via Swagger UI / curl

### Via Swagger UI

1. Ouvrir [http://localhost:8084/swagger-ui.html](http://localhost:8084/swagger-ui.html)
2. Exécuter `POST /api/auth/signin` avec les identifiants → copier le `accessToken`
3. Cliquer sur **Authorize** (🔒) → entrer `Bearer <token>` → valider
4. Ouvrir `POST /api/testapi/checkApi` → les exemples sont pré-remplis → cliquer **Execute**

<img width="30%" height="30%" src="https://github.com/user-attachments/assets/babea689-6356-48a7-affc-5524132ef6d0" />
<img width="30%" height="30%" src="https://github.com/user-attachments/assets/d4ad5c0a-f395-485c-b754-335d9544bc1a" />
<img width="30%" height="30%" src="https://github.com/user-attachments/assets/eb5ec834-371f-4ea0-a127-1a01a16367f8" />



### Via curl

```bash
# 1. Se connecter (retourne accessToken + refreshToken)
RESPONSE=$(curl -s -X POST http://localhost:8084/api/auth/signin \
  -H "Content-Type: application/json" \
  -d '{"username":"user1","password":"password123"}')
TOKEN=$(echo $RESPONSE | jq -r '.accessToken')
REFRESH=$(echo $RESPONSE | jq -r '.refreshToken')

# 2. Lancer un test d'API
curl -X POST http://localhost:8084/api/testapi/checkApi \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $TOKEN" \
  -d '{
    "method": "GET",
    "apiUrl": "https://jsonplaceholder.typicode.com/posts/1",
    "statusCode": 200,
    "expectedOutput": "{\"userId\": 1, \"id\": 1}"
  }'

# 3. Renouveler le token (quand l'access token expire)
NEW_RESPONSE=$(curl -s -X POST http://localhost:8084/api/auth/refresh-token \
  -H "Content-Type: application/json" \
  -d "{\"refreshToken\":\"$REFRESH\"}")
TOKEN=$(echo $NEW_RESPONSE | jq -r '.accessToken')
REFRESH=$(echo $NEW_RESPONSE | jq -r '.refreshToken')
```

## Authentification

Tous les endpoints de test nécessitent un token JWT. Deux méthodes de connexion sont disponibles :

| Méthode | Description |
|---------|-------------|
| **JWT** | Inscription (`POST /api/auth/signup`) + Connexion (`POST /api/auth/signin`) → `accessToken` + `refreshToken` dans l'en-tête `Authorization: Bearer <token>` |
| **Google OAuth2** | Cliquer sur « Se connecter avec Google » sur la page de login → le backend crée le compte automatiquement et retourne un JWT + refresh token |

> Google OAuth2 nécessite les variables `GOOGLE_CLIENT_ID` et `GOOGLE_CLIENT_SECRET` configurées au démarrage Docker. Sans elles, seul le login JWT fonctionne.

### Renouvellement des tokens (Refresh Token)

Le système utilise un mécanisme de **rotation de tokens** pour maintenir la session utilisateur sans re-authentification :

| Paramètre | Valeur | Variable d'environnement |
|-----------|--------|-------------------------|
| Durée access token | **30 minutes** | `JWT_EXPIRES=1800000` |
| Durée refresh token | **7 jours** | `JWT_REFRESH_EXPIRES=604800000` |

**Flux de renouvellement :**

```
Frontend                    Backend
┌──────────┐               ┌──────────────────┐
│ Requête  │──── 401 ─────>│ Token expiré     │
│          │               │                  │
│ Intercep │──POST────────>│ /api/auth/       │
│ teur     │  refreshToken │ refresh-token    │
│ Angular  │<─────────────>│ Nouveau access + │
│          │               │ refresh token    │
│ Rejeu    │──── 200 ─────>│ Requête originale│
└──────────┘               └──────────────────┘
```

**Endpoint : `POST /api/auth/refresh-token`**

```json
// Requête
{ "refreshToken": "eyJhbGciOiJIUzUxMiJ9..." }

// Réponse (succès)
{
  "accessToken": "eyJhbGciOiJIUzUxMiJ9...",
  "refreshToken": "eyJhbGciOiJIUzUxMiJ9...",
  "tokenType": "Bearer"
}

// Réponse (refresh token expiré) → 401
{ "message": "Refresh token is expired. Please sign in again." }
```

> **Note :** L'implémentation actuelle est **stateless** (sans stockage en base de données). Le refresh token est un JWT signé avec une durée de vie de 7 jours. Une amélioration future pourrait ajouter la révocation via MongoDB.

<img width="50%" height="50%" src="https://github.com/user-attachments/assets/a578a9ac-32aa-4c31-9b3b-87c72aeacbf3" />

## Démarrage rapide

### Prérequis

- Docker et Docker Compose installés

### Lancement

```powershell
# Premier démarrage (build des images)
.\start-taf-local.ps1 -Mode team2 -Build

# Redémarrage rapide sans rebuild (recommandé après le premier build)
.\start-taf-local.ps1 -Mode team2 -Restart

# Arrêter les conteneurs (données MongoDB conservées)
.\start-taf-local.ps1 -Mode team2 -Stop

# Voir le statut de tous les conteneurs
.\start-taf-local.ps1 -Status

# Nettoyage complet (supprime conteneurs + volumes MongoDB)
.\start-taf-local.ps1 -Clean

# Ou manuellement
docker compose -f docker-compose-local-test.yml up -d --build
```

### Vérification

| Élément | URL | Résultat attendu |
|---------|-----|-------------------|
| Frontend | http://localhost:4300 | Page de connexion |
| Swagger UI | http://localhost:8084/swagger-ui.html | Interface API |
| Health check | http://localhost:8084/actuator/health | `{"status":"UP"}` |
| Mongo Express | http://localhost:8881 | Interface admin MongoDB |

## Améliorations apportées par l'Équipe 3

### Phase 1 — Diagnostic & Correction

- Ajout du microservice `testapi-team2` à la configuration Docker (il était absent, toute la chaîne de test était non-fonctionnelle)
- Correction des NPE et exceptions non gérées dans `RequestController` (renommé `TestRequestExecutor` en Phase 3) — crash quand API cible injoignable
- Résolution du crash MongoDB au démarrage (erreur de clé dupliquée E11000 sur `roles`)
- Unification de la version Java à 17 pour tous les modules (était un mélange de 8/11/17)
- Mise à jour de Spring Boot `3.3.5` → `3.5.10` et suppression de ~23 CVE critiques/élevées
- Correction des IPs codées en dur, fautes de frappe et crédentiels exposés dans les `.env`
- Ajout de valeurs par défaut réalistes dans Swagger (`@Schema(example)`)

### Phase 2 — Authentification & Qualité du code

**JWT via Swagger UI :**
- Activation du `AuthController` (fichier renommé de `.java_` → `.java`)
- Configuration de Spring Security avec des règles d'accès granulaires
- Ajout du schéma de sécurité OpenAPI pour le bouton Authorize dans Swagger
- Résolution de l'incompatibilité jjwt 0.9.1 avec Java 17

**Google OAuth2 :**
- Intégration de `spring-boot-starter-oauth2-client` avec le fournisseur Google
- Création du `OAuth2LoginSuccessHandler` : résolution d'utilisateur (googleId → email → création)
- Composant Angular `OAuth2CallbackComponent` pour traiter le retour de Google
- Bouton « Se connecter avec Google » sur la page de connexion

**Correction de l'authentification frontend :**
- Correction de l'intercepteur Angular : en-tête `x-access-token` → `Authorization` (convention Spring Boot)
- Correction du nom de champ JWT : `data.accessToken` → `data.token || data.accessToken` (compatibilité avec le microservice `auth` qui utilise Lombok `@Getter` sur `private String token`)

**Correction du microservice TestAPI :**
- Migration `javax.validation` → `jakarta.validation` (requis par Spring Boot 3.x)
- Correction du bug `NullNode` dans `checkOutput()` : Jackson désérialise JSON `null` en `NullNode`, pas en Java `null` — les tests retournaient toujours `false`
- Ajout d'une garde `responseTime <= 0` dans `checkResponseTime()` pour éviter les échecs quand le temps de réponse n'est pas spécifié
- Optimisation du Dockerfile : ajout de `-DskipTests -B` au build Maven

**Qualité du code :**
- Suppression de 20+ imports inutilisés et méthodes mortes dans 6 modules
- Correction d'un bug de logique inversée dans `UserService.update()` (`isEmpty()` → `!isEmpty()`)
- Ajout d'annotations `@NonNull` pour supprimer les avertissements du compilateur
- Réécriture du README avec documentation complète des tests d'API

### Phase 2 — Renouvellement des tokens (Refresh Token)

**Backend (Spring Boot) :**
- Ajout de `generateRefreshToken()` et `getUserNameFromExpiredJwtToken()` dans `JwtUtils` pour gérer la création et la validation des refresh tokens
- Nouvel endpoint `POST /api/auth/refresh-token` dans `AuthController` avec rotation de tokens (un nouveau access token ET un nouveau refresh token sont émis à chaque renouvellement)
- Nouveau DTO `RefreshTokenRequest` pour la requête de renouvellement
- Extension de `JwtResponse` pour inclure le `refreshToken` dans la réponse de connexion
- Mise à jour de `OAuth2LoginSuccessHandler` pour générer un refresh token lors de la connexion Google OAuth2
- Configuration via `application.yml` : `jwtRefreshExpirationMs` (7 jours par défaut)

**Frontend (Angular) :**
- Réécriture complète de `auth.interceptor.ts` : détection du 401, appel automatique au refresh endpoint, file d'attente des requêtes concurrentes via `BehaviorSubject`, rejeu transparent
- Ajout de `saveRefreshToken()` / `getRefreshToken()` dans `TokenStorageService` (sessionStorage)
- Ajout de `refreshToken()` dans `AuthService` pour appeler l'endpoint de renouvellement
- Compatibilité des noms de champs : `data.refreshToken || data.refresh` (backend direct vs microservice auth via gateway)

**Tests unitaires ajoutés :**
- 3 tests dans `JwtUtilsTest` : génération du refresh token, extraction du username depuis un token expiré, rejet d'un refresh token invalide
- 3 tests dans `AuthControllerTest` : renouvellement réussi, refresh token expiré (401), refresh token invalide (401)
- Mise à jour de `JwtResponseTest` pour le constructeur à 7 paramètres

**Configuration Docker :**
- Ajout de la variable `JWT_REFRESH_EXPIRES` dans `docker-compose-local-test.yml`

### Phase 2 — Persistance MongoDB & Corrections frontend

**Backend — Persistance MongoDB :**
- Nouvelle entité `ApiTestDefinition` (`api_test_definitions`) : document MongoDB stockant les définitions de tests par utilisateur (méthode, URL, headers, sortie attendue, etc.)
- Nouveau `ApiTestDefinitionRepository` avec requête `findByUsername()` pour l'isolation par utilisateur JWT
- Nouveau `ApiTestDefinitionController` : CRUD complet à `/api/testapi/definitions` (GET, POST, PUT, DELETE) avec vérification de propriété (403 si l'utilisateur n'est pas le propriétaire)
- 9 tests unitaires couvrant le CRUD, la vérification de propriété, et les cas 404/403

**Frontend — Persistance HTTP & Édition :**
- `TestApiService` : ajout de `loadDefinitions()`, `addTestOnList()` (POST), `updateTest()` (PUT), `deleteTest()` (DELETE) avec conversion `toBackend()` / `fromBackend()`
- `TestExecution` (anciennement `testModel2`) : ajout du champ `mongoId?: string` pour tracer l'ID MongoDB
- `TestApiComponent` : chargement des définitions au `ngOnInit()`, ajout de `editTest()` pour ouvrir le dialogue en mode modification
- `AddTestDialogComponent` : mode édition avec pré-remplissage des champs, titre dynamique « Ajouter » / « Modifier »
- Bouton crayon dans la colonne Action du tableau

**Corrections de bugs frontend :**
- `deleteTest()` utilisait `id - 1` comme index → remplacé par `findIndex()` + renumérotation séquentielle
- `ngOnInit()` appelé à chaque fermeture de dialogue → supprimé (fuite d'abonnements et conditions de course)
- `onGherkinTestsReady()` appelait `clearTests()` avant d'ajouter les tests Gherkin → les tests existants sont maintenant conservés

**Infrastructure :**
- Ajout de `EUREKA_INSTANCE_PREFER_IP_ADDRESS: "true"` dans `docker-compose-local-test.yml` pour résoudre les erreurs 500 intermittentes (Eureka enregistrait le container ID au lieu de l'IP)

**Nettoyage :**
- Suppression de `TestController` (endpoints scaffolding obsolètes `/api/test/all`, `/api/test/user`, `/api/test/admin`) et de ses tests
- Suppression de la règle `permitAll()` pour `/api/test/**` dans `WebSecurityConfig`

> **Note :** Le schéma `api_test_definitions` est un design préliminaire pour les besoins du module TestAPI. Il est prévu de l'harmoniser avec les collections des autres équipes (Selenium, Gatling, Performance) lors d'une phase de consolidation ultérieure.

### Phase 2 — Timeout, Temps de réponse & Corrections

**Backend — Timeout et `/slow` endpoint (TestAPI microservice) :**
- Nouveau `TimeoutConfig` : `HttpClient` Apache avec connect/socket timeout de 10 secondes (configurable via `testapi/application.yml`)
- Gestion de `SocketTimeoutException` dans `TestRequestExecutor` (anciennement `RequestController`) : les requêtes qui dépassent le timeout retournent un message d'erreur clair au lieu de bloquer indéfiniment
- Activation de la validation du temps de réponse dans `checkResponseTime()` (était commentée) : compare `actualResponseTime` vs `responseTime` attendu
- Nouvel endpoint de développement `GET /slow?delay=MS` dans `SlowEndpointController` (extrait de `TestApiController` en Phase 3) pour tester le comportement timeout (bornes : 0–120 000 ms)
- Champ `actualResponseTime` ajouté à la réponse `Answer` pour retourner le temps de réponse mesuré

**Frontend — Affichage du temps de réponse réel :**
- Colonne unique TDR scindée en deux : « TDR attendu (ms) » (seuil défini par l'utilisateur, peut être vide) et « TDR (ms) » (temps réel mesuré, vert/rouge)
- Libellé du formulaire renommé : « Temps de réponse » → « Temps de réponse attendu (ms) »
- Spinner (`mat-spinner`) pendant l'exécution de chaque test (remplace le `?` statique)
- Ajout de `actualResponseTime` dans `testResponseModel` et `TestExecution` (anciennement `testModel2`)
- Les assertions `responseTime` et `expectedHeaders` sont maintenant transmises au backend proxy

**Corrections Gherkin (Phase 3 → corrections) :**
- Bug du curseur : le curseur sautait en fin de texte après chaque frappe (coloration syntaxique réinitialisant la position)
- Correction de `gherkin-editor.component.css` : `.editor-pane` n'était pas correctement dimensionné pour couvrir la zone d'édition

**Sécurité & Robustesse :**
- Correction d'un ReDoS (Regular Expression Denial of Service) dans la regex de validation d'URL — signalé par CodeQL (sévérité haute)
- Validation du paramètre `delay` de `/slow` : borné entre 0–120 000 ms, rejet des valeurs hors limites avec 400 Bad Request

**Tests unitaires ajoutés (backend) :**
- 2 tests de couverture pour `TestApiRequest` : `responseTime` et `expectedHeaders` getters
- Test de `WebSecurityConfig` pour les nouvelles routes protégées

### Phase 3 — Mode Gherkin (Éditeur BDD)

**Frontend (Angular) :**
- Nouveau `GherkinParserService` : parsing de texte Gherkin via un **parseur natif TypeScript** (expressions régulières ligne par ligne) → conversion en `TestExecution[]`, et conversion inverse `TestExecution[] → Gherkin`. Aucune dépendance externe requise
- Nouveau `GherkinEditorComponent` : éditeur plein écran avec coloration syntaxique CSS en temps réel (mots-clés, steps, strings, nombres, commentaires, tags), aperçu latéral des tests détectés, import/export `.feature`, support Tab
- Modification de `TestApiComponent` : bouton de bascule Mode Gherkin / Mode Tableau, conversion bidirectionnelle automatique
- Ajout de `clearTests()` dans `TestApiService` pour réinitialiser la liste avant import Gherkin

### Phase 3 — Code Quality, Security Hardening & Docker Optimization

**Externalisation des secrets :**
- Création de `.env.example` : template avec variables placeholder pour MongoDB, JWT, Google OAuth2
- Mise à jour de `.gitignore` : patterns `.env` et `**/.env` pour empêcher les commits accidentels
- Remplacement des identifiants codés en dur dans `docker-compose-local-test.yml` et `application.yml` par des références `${VAR}` lues depuis `.env`
- Suppression du fichier `backend/.env` du suivi Git (contenait des secrets)

**Suppression des dépendances inutilisées :**
- Suppression de 12 dépendances legacy dans `backend/pom.xml` : MySQL, H2, Eureka, Zuul, Ribbon, Gateway, commons-codec, httpclient5
- Restauration de `javax.xml.bind:jaxb-api:2.3.1` (requis par jjwt 0.9.1 sur Java 17+)
- Nettoyage de la section `<dependencyManagement>` (suppression du BOM Spring Cloud)
- Suppression d'`EurekaItem.java` (code mort) et de `@EnableDiscoveryClient`

**Migration du package Java testapi :**
- Renommage `org.requests` → `ca.etsmtl.taf.testapi` (convention projet)
- Renommage `org.config` → `ca.etsmtl.taf.testapi.config`
- Renommage `org.utils` → `ca.etsmtl.taf.testapi.util`
- Renommage de la classe `RequestController` → `TestRequestExecutor` (responsabilité plus claire)

**Extraction de la logique métier vers des services :**
- Création de `UserRegistrationService` : extraction de `existsByUsername()`, `existsByEmail()`, `registerUser()` depuis `AuthController`
- Création de `GatlingExecutionService` : extraction de la logique d'exécution Gatling depuis `GatlingApiController`
- Réécriture de `AuthControllerTest` : mock de `UserRegistrationService` au lieu des repositories individuels
- Mise à jour de `WebSecurityConfigTest` : ajout du mock `UserRegistrationService`

**Correction du bug OAuth2 auto-logout :**
- L'intercepteur Angular interceptait les requêtes vers `/api/auth/refresh-token`, créant une boucle récursive de déconnexion
- Ajout d'une vérification d'URL : les requêtes vers le refresh endpoint contournent l'intercepteur

**Optimisation des images Docker :**
- 4 Dockerfiles convertis en builds multi-stage (builder → runtime JRE/nginx uniquement)
- Création de `.dockerignore` pour auth et user (exclusion target/, node_modules/, .git/)
- Réduction significative de la taille des images (plus de build tools ni code source dans l'image finale)

**Ajout de JaCoCo au module testapi :**
- `maven-surefire-plugin` 3.2.5 et `jacoco-maven-plugin` 0.8.12 ajoutés à `testapi/pom.xml`
- Rapport JaCoCo généré dans `testapi/target/site/jacoco/index.html`

**Renommage des modèles TypeScript :**
- `test_model` (snake_case) → `TestDefinition` (PascalCase, nom sémantique)
- `testmodel2` → `TestExecution`
- Mise à jour de tous les imports dans les composants et services

**Dashboard MongoDB (collections de résultats) :**
- Nouvelles entités `TestRun` et `TestCaseResult` avec repositories Spring Data
- Nouveau `TestResultService` pour la persistance et l'interrogation des résultats
- Nouveau `TestResultController` : endpoints REST pour l'accès aux données du dashboard

**Corrections issues de la revue Copilot PR :**
- Remplacement de tous les `System.out.println` par slf4j (`log.debug` / `log.warn` / `log.error`) dans `TestRequestExecutor` et `TimeoutConfig`
- Correction du bug `checkResponseHeaders()` : un en-tête manquant ne faisait pas échouer le test (retournait `true` au lieu de `false`)
- Correction de `JsonComparator` : ajout de la vérification des bornes de tableau (`array2.size()`) pour éviter les NPE
- Isolement de l'endpoint `/slow` dans `SlowEndpointController` avec `@Profile({"dev", "local", "default"})` pour prévenir les abus en production
- OAuth2 : `ifPresent` → `orElseThrow` pour l'attribution du rôle `ROLE_USER` (empêche les utilisateurs sans rôle)
- `environment.prod.ts` : URL OAuth2 changée de `localhost:8084` à chemin relatif `/my-backend`
- Correction du Javadoc `AuthController` : clarification que les refresh tokens ne sont pas invalidés côté serveur
- Suppression de l'import inutilisé `DisabledIfEnvironmentVariable` dans `ApplicationTests`
- Enregistrement de `GherkinEditorComponent` et `MatTooltipModule` dans `AppModule`

> **Note :** L'implémentation initiale utilisait `@cucumber/gherkin` + `@cucumber/messages`, mais une incompatibilité de la v32 (`StepKeywordType` manquant) causait une page blanche au démarrage. Le parseur a été réécrit en TypeScript natif, éliminant toute dépendance externe et réduisant le bundle de 879 KB à 686 KB.

**Tests unitaires frontend ajoutés :**
- `GherkinParserService` : 16 tests (parsing simple/multi-scénarios, tous les types de steps, erreurs, round-trip, template)
- `GherkinEditorComponent` : 14 tests (création, chargement, parsing, coloration syntaxique, aperçu, émission d'événements)
- Mise à jour de `TestApiComponent` spec : ajout des providers requis + 6 tests pour le mode Gherkin

### Phase 3 — Tests unitaires de régression

- Ajout de JaCoCo pour le module testapi (`surefire 3.2.5` + `jacoco 0.8.12`)
- Réécriture de `AuthControllerTest` (13 tests) : mock de `UserRegistrationService` au lieu des repositories
- Mise à jour de `WebSecurityConfigTest` : ajout du mock `UserRegistrationService`
- Restauration de `jaxb-api:2.3.1` dans `backend/pom.xml` (requis par jjwt 0.9.1 sur Java 17+)
- **87 tests backend passing, 0 échecs, 98% couverture lignes sur les classes équipe**

## Technologies

| Composant | Version | Rôle |
|-----------|---------|------|
| Java | 17 | Langage backend |
| Spring Boot | 3.5.10 | Framework backend |
| **Rest-Assured** | **5.5.0** | **Exécution des tests d'API** |
| Apache HttpClient | 5.x | Client HTTP avec timeout configurable (TestAPI) |
| Angular | 13.3 | Framework frontend |
| MongoDB | latest | Stockage utilisateurs/rôles |
| Maven | 3.9+ | Build backend |
| jjwt | 0.9.1 | Tokens JWT |
| springdoc-openapi | 2.6.0 | Swagger UI |
| Parseur Gherkin natif | — | Parsing Gherkin (BDD) côté frontend (TypeScript, sans dépendance externe) |

## Tests unitaires (régression)

Le module dispose de **175 tests unitaires** au total (backend + frontend) couvrant la sécurité, les contrôleurs, les entités, les services et les composants.

| Module | Tests | Résultat |
|---|---|---|
| Backend (JUnit 5 + Mockito) | 87 (86 réussis, 1 ignoré) | ✅ 0 échec |
| Frontend (Karma + Jasmine) | 88 | ✅ 0 échec |
| **Total** | **175** | **0 échec** |

| Métrique (Backend) | Valeur |
|---|---|
| Couverture instructions | **100%** (toutes les classes de l'équipe) |
| Couverture branches | **100%** (toutes les classes de l'équipe) |
| Couverture lignes | **100%** (toutes les classes de l'équipe) |

### Exécution

```powershell
# Script en un clic (depuis la racine du projet)
.\testapi-Service\run-tests-testapi.ps1

# Ou manuellement
cd testapi-Service
mvn test -pl backend -am
```

> **Prérequis** : JDK 17. Le rapport de couverture JaCoCo est généré dans `backend/target/site/jacoco/index.html`.

### Périmètre couvert

| Couche | Classes testées | Tests |
|---|---|---|
| JWT | `JwtUtils`, `AuthTokenFilter`, `AuthEntryPointJwt` | 21 |
| OAuth2 | `OAuth2LoginSuccessHandler` | 6 |
| Services | `UserDetailsImpl`, `UserDetailsServiceImpl` | 10 |
| Config | `WebSecurityConfig` | 3 |
| Contrôleurs | `AuthController`, `OAuth2Controller`, `TestApiController`, `ApiTestDefinitionController` | 26 |
| Services | `UserRegistrationService` | 3 |
| Entités / DTOs | `User`, `JwtResponse`, `MessageResponse`, `RefreshTokenRequest`, `TestApiRequest` | 15 |
| Utilitaires | `JsonComparator`, `TestRequestExecutor` | 4 |
| Application | `TestAutomationFrameworkApplicationTests` | 1 |

Les contrôleurs d'autres équipes (`TestSeleniumController`, `GatlingApiController`) ne sont pas testés car ils nécessitent des services externes.

### Documentation détaillée

Le rapport complet (matrice de tests, couverture par package, justifications) est disponible dans le dépôt :  
[TEST-REPORT.md](https://github.com/Automated-Test-Framework/TAF-FALL-2025/blob/feature/RefineThings/testapi-Service/TEST-REPORT.md)

## Liens utiles

- [README du module](https://github.com/Automated-Test-Framework/TAF-FALL-2025/blob/dev/testapi-Service/README.md)
- [CONVENTIONS.md](https://github.com/Automated-Test-Framework/TAF-FALL-2025/blob/dev/testapi-Service/documentation/CONVENTIONS.md)
- [CONTRIBUTING.md](https://github.com/Automated-Test-Framework/TAF-FALL-2025/blob/dev/testapi-Service/CONTRIBUTING.md)
- [TEST-REPORT.md](https://github.com/Automated-Test-Framework/TAF-FALL-2025/blob/feature/RefineThings/testapi-Service/TEST-REPORT.md)
