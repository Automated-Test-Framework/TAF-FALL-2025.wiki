## Vue d'ensemble

Le module **Tests de Performance** permet aux utilisateurs de mesurer la réactivité et la stabilité de leurs APIs et services en simulant des charges d'utilisateurs. Le système intègre deux outils de référence de l'industrie :
- **Gatling** : Pour des tests de charge basés sur des scénarios complexes et une analyse statistique évoluée (Scala/Akka).
- **JMeter** : Pour des tests de performance polyvalents (HTTP, HTTPS, FTP) utilisant des plans de test basés sur des threads.

Les utilisateurs configurent leurs tests via une interface à étapes (stepper) et visualisent les résultats sous forme de rapports détaillés directement dans l'application.

Ce module est développé par l'**Équipe 4** (Automne 2024) dans le cadre de l'extension des capacités de TAF.

## Architecture

### Microservices

| Service | Rôle | Port hôte → interne |
|---------|------|---------------------|
| **frontend** | Interface Angular — configuration et visualisation des tests | 4400 → 4200 |
| **backend** | API Spring Boot — Proxy, authentification et exécution des tests | 8085 → 8080 |
| **mongodb** | Persistance des métriques et configurations | 27017 |

### Flux d'exécution

1. **Frontend Angular** — L'utilisateur configure le test de performance (Gatling ou JMeter) via un assistant à étapes.
2. **Backend** — Reçoit la configuration, déclenche l'exécution du moteur approprié (Gatling/JMeter) et enregistre les résultats.
3. **Moteur d'exécution** — Appelle l'API ou le service cible avec la charge configurée.
4. **Rapports** — Le backend génère un rapport HTML interactif stocké sur le serveur, accessible depuis le frontend via un lien direct.
5. **Base de données** — Les métadonnées et statistiques du test sont persistées dans MongoDB.

## Utilisation — Interface Angular

L'interface utilise des **Steppers** (assistants à étapes) pour guider l'utilisateur.

### Gatling API

1. **Configuration** : Nom du scénario, nom de la requête et URL de base.
2. **Requête** : Méthode HTTP (GET, POST, etc.), URI et corps JSON.
3. **Profil de charge** : Choix entre :
   - `Smoke Test` : Charge minimale.
   - `Load Test` : Simulation de trafic attendu.
   - `Stress Test` : Recherche des limites du système.
   - `Spike Test` : Pics de trafic soudains.
4. **Validation** : Définition des critères d'acceptation (Temps de réponse moyen, % d'échecs toléré, percentiles).
5. **Récapitulatif** : Révision avant lancement.

### JMeter API

Supporte les protocoles **HTTP**, **HTTPS** et **FTP**.

1. **Protocole** : Sélection du protocole cible.
2. **Détails** : URL/Domaine, Port et identifiants (pour FTP).
3. **Paramètres** : Méthode, Chemin (URI) et corps de requête ou fichier distant (FTP).
4. **Profil de charge** : Nombre d'utilisateurs (threads), temps de montée (ramp-up), durée et nombre de boucles.
5. **Révision** : Validation finale des paramètres.

## Format des requêtes et réponses

### Requête Gatling — `POST /api/performance/gatling/runSimulation`

```json
{
  "simulationStrategy": "LOAD_TEST",
  "testBaseUrl": "https://api.example.com",
  "testScenarioName": "Scenario 1",
  "testRequestName": "Get Users",
  "testUri": "/v1/users",
  "testMethodType": "GET",
  "testUsersNumber": 100,
  "testRampUpDuration": 10,
  "assertionMeanResponseTime": 500,
  "assertionFailedRequestsPercent": 1.0
}
```

### Requête JMeter HTTP — `POST /api/performance/jmeter/http`

```json
{
  "protocol": "http",
  "domain": "api.example.com",
  "port": "8080",
  "path": "/api/resource",
  "method": "POST",
  "data": "{\"id\": 123}",
  "nbThreads": "10",
  "rampTime": "5",
  "duration": "60",
  "loop": "1"
}
```


## Démarrage rapide

### Prérequis
- Docker Desktop
- Java 17 (pour exécution locale)
- JMeter installé localement (si exécution hors Docker - configurer `JMETER_INSTALL_DIR` dans `.env`)

### Lancement via Docker

```bash
docker compose -f docker-compose-local-test.yml up -d --build
```

L'interface est alors accessible sur [http://localhost:4400](http://localhost:4400).

## Technologies

| Composant | Technologie | Version |
|-----------|-------------|---------|
| Core | Spring Boot | 3.x |
| Performance | Gatling | 3.11.x |
| Performance | JMeter | 5.6.3 |
| Langage | Java / Scala | 17 / 2.13 |
| Frontend | Angular | 14+ |
| Database | MongoDB | latest |

