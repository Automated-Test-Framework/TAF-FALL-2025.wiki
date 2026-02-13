# Tests API

## Vue d'ensemble

Le module **Tests API** permet aux utilisateurs d'exécuter des tests d'API via **Rest-Assured** à travers l'interface web TAF. L'utilisateur configure un test (méthode HTTP, URL cible, code de statut attendu, en-têtes, corps) dans le frontend Angular, et le backend achemine la requête vers le microservice TestAPI qui exécute le test et retourne les résultats.

Ce module est développé par l'**Équipe 3** dans le cadre du **Projet #3 — Améliorer les tests d'API avec Rest-Assured**.

## Architecture

Le module se compose de plusieurs microservices déployés via Docker :

| Service | Description | Port (Docker) |
|---------|-------------|---------------|
| **backend** | API principale, authentification JWT/OAuth2, routage des requêtes | 8084 (→ 8080 interne) |
| **testapi** | Exécution des tests d'API via Rest-Assured | 8086 (→ 8082 interne) |
| **selenium** | Exécution des tests d'interface via Selenium WebDriver | 4445 |
| **frontend** | Interface Angular | 4300 |
| **mongodb** | Base de données centrale | 27017 |

Tous les services s'enregistrent auprès d'**Eureka** (registry, port 8761) pour la découverte de services.

### Flux d'une requête de test API

```
Frontend (Angular)  →  Backend (port 8084)  →  TestAPI (port 8086)  →  API cible externe
                                                     ↓
                                              Rest-Assured exécute
                                              le test et retourne
                                              le résultat (pass/fail)
```

## Authentification

Le backend supporte deux méthodes d'authentification :

### JWT (JSON Web Token)

Authentification classique par nom d'utilisateur et mot de passe :

1. **Inscription** : `POST /api/auth/signup` avec `fullName`, `username`, `email`, `password`, `role`
2. **Connexion** : `POST /api/auth/signin` avec `username`, `password` → retourne un `accessToken`
3. **Accès protégé** : Ajouter le token dans l'en-tête `Authorization: Bearer <token>`

Le token est signé avec l'algorithme **HS512** et expire après **24 heures**.

### Google OAuth2

Connexion via un compte Google en un clic :

1. L'utilisateur clique sur **« Se connecter avec Google »** sur la page de connexion
2. Google authentifie l'utilisateur et renvoie ses informations (nom, email)
3. Le backend crée automatiquement un compte (ou lie un compte existant) dans MongoDB
4. Un token JWT est généré et transmis au frontend
5. L'utilisateur est connecté automatiquement

> **Configuration requise** : Les variables d'environnement `GOOGLE_CLIENT_ID` et `GOOGLE_CLIENT_SECRET` doivent être définies avant de démarrer le conteneur Docker backend.

<img width="50%" height="50%" src="https://github.com/user-attachments/assets/67aaf92b-e78b-4228-b60c-0ce290ff5319" />

## Documentation API (Swagger UI)

Swagger UI est accessible à l'adresse : **http://localhost:8084/swagger-ui.html**

### Utilisation

1. Inscrivez-vous via `POST /api/auth/signup` (valeurs par défaut pré-remplies)
2. Connectez-vous via `POST /api/auth/signin` — copiez le `accessToken` de la réponse
3. Cliquez sur le bouton **Authorize** (🔒) en haut à droite
4. Entrez `Bearer <votre-token>` et validez
5. Tous les endpoints protégés sont maintenant accessibles

<img width="60%" height="60%" src="https://github.com/user-attachments/assets/25ad9a13-561a-4f3e-b7c7-f89bdf697ee3" />

### Endpoints principaux

| Endpoint | Méthode | Description | Accès |
|----------|---------|-------------|-------|
| `/api/auth/signup` | POST | Inscription d'un nouvel utilisateur | Public |
| `/api/auth/signin` | POST | Connexion et obtention du token JWT | Public |
| `/api/oauth2/login-url` | GET | URL de connexion Google OAuth2 | Public |
| `/api/testapi/checkApi` | POST | Lancer un test d'API Rest-Assured | JWT requis |
| `/api/testselenium/**` | POST | Lancer un test Selenium | JWT requis |
| `/api/gatling/**` | POST | Lancer un test Gatling | JWT requis |

## Démarrage rapide

### Prérequis

- Docker et Docker Compose installés

### Lancement

Depuis la racine du dépôt :

```powershell
# Démarrage de Team 2 (Tests API)
.\start-taf-local.ps1 -Mode team2 -Build

# Ou manuellement
docker compose -f docker-compose-local-test.yml up -d --build
```

### Avec Google OAuth2

```powershell
$env:GOOGLE_CLIENT_ID = "votre-client-id.apps.googleusercontent.com"
$env:GOOGLE_CLIENT_SECRET = "votre-client-secret"
docker compose -f docker-compose-local-test.yml up -d --build backend-team2
```

### Vérification

| Élément | URL | Résultat attendu |
|---------|-----|-------------------|
| Frontend | http://localhost:4300 | Page de connexion |
| Swagger UI | http://localhost:8084/swagger-ui.html | Interface API |
| Eureka | http://localhost:8761 | TEAM2 enregistré |
| Health check | http://localhost:8084/actuator/health | `{"status":"UP"}` |

## Améliorations apportées

### Phase 1 — Diagnostic & Correction

- Ajout du microservice `testapi-team2` à la configuration Docker (il était absent)
- Correction des NPE et exceptions non gérées dans `RequestController` (testapi)
- Résolution du crash MongoDB au démarrage (erreur de clé dupliquée E11000)
- Unification de la version Java à 17 pour tous les modules (était 8/11/17 mélangé)
- Mise à jour de Spring Boot `3.3.5` → `3.5.10` et suppression de ~23 CVE critiques/élevées
- Correction des IPs codées en dur, fautes de frappe et crédentiels exposés dans les `.env`
- Ajout de valeurs par défaut réalistes dans Swagger (`@Schema(example)`)

### Phase 2 — Authentification JWT & OAuth2

**JWT via Swagger UI :**
- Activation du `AuthController` (fichier renommé de `.java_` → `.java`)
- Configuration de Spring Security avec des règles d'accès granulaires (était `"/**".permitAll()`)
- Ajout du schéma de sécurité OpenAPI (`@SecurityScheme`) pour le bouton Authorize dans Swagger
- Résolution de l'incompatibilité jjwt 0.9.1 avec Java 17 (ajout de `jaxb-api`)

**Google OAuth2 :**
- Intégration complète de `spring-boot-starter-oauth2-client` avec le fournisseur Google
- Création du `OAuth2LoginSuccessHandler` : résolution d'utilisateur (googleId → email → création)
- Composant Angular `OAuth2CallbackComponent` pour traiter le retour de Google
- Bouton « Se connecter avec Google » sur la page de connexion

**Qualité du code :**
- Suppression de 20+ imports inutilisés et méthodes mortes dans 6 modules
- Correction d'un bug de logique inversée dans `UserService.update()`
- Ajout d'annotations `@NonNull` pour supprimer les avertissements du compilateur
- Réécriture complète du README avec documentation à jour

## Technologies

| Composant | Version |
|-----------|---------|
| Java | 17 |
| Spring Boot | 3.5.10 |
| Angular | 14 |
| Rest-Assured | 5.5.0 |
| Selenium Java | 4.27.0 |
| MongoDB | latest |
| jjwt | 0.9.1 |
| springdoc-openapi | 2.6.0 |

## Liens utiles

- [README du module](https://github.com/Automated-Test-Framework/TAF-FALL-2025/blob/dev/testapi-Service/README.md)
- [CONVENTIONS.md](https://github.com/Automated-Test-Framework/TAF-FALL-2025/blob/dev/testapi-Service/documentation/CONVENTIONS.md)
- [CONTRIBUTING.md](https://github.com/Automated-Test-Framework/TAF-FALL-2025/blob/dev/testapi-Service/CONTRIBUTING.md)
