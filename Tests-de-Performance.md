## Vue d'ensemble

Le module **Tests de Performance** permet aux utilisateurs de mesurer la réactivité et la stabilité de leurs APIs et services en simulant des charges d'utilisateurs. Le système intègre deux outils de référence de l'industrie :
- **Gatling** : Pour des tests de charge basés sur des scénarios complexes et une analyse statistique évoluée.
- **JMeter** : Pour des tests de performance polyvalents (HTTP, HTTPS, FTP) utilisant des plans de test basés sur des threads.

Les utilisateurs configurent leurs tests via une interface à étapes (stepper) et visualisent les résultats sous forme de rapports détaillés directement dans l'application.

Une nouvelle fonctionnalité permet également de **générer automatiquement un plan de test JMeter à partir d’un prompt en langage naturel**. Cette génération assistée par IA agit comme une couche de préparation en amont du pipeline JMeter existant : elle pré-remplit les paramètres du formulaire, puis l’utilisateur valide et lance le test normalement.

---

## Architecture

### Microservices

| Service | Rôle | Port hôte → interne |
|---------|------|---------------------|
| **frontend** | Interface Angular — configuration et visualisation des tests | 4400 → 4200 |
| **backend** | API Spring Boot — Proxy, authentification et exécution des tests | 8085 → 8080 |
| **test-generation-service** | Microservice FastAPI — génération IA des plans JMeter à partir d’un prompt | 8090 → 8090 |
| **mongodb** | Persistance des métriques et configurations | 27017 |

### Architecture globale

```mermaid
flowchart LR
  U[Utilisateur] --> FE[Frontend Angular]
  FE --> BE[Backend Spring Boot]
  FE --> TG[Test Generation Service FastAPI]
  TG --> BAML[BAML]
  BAML --> LLM[LLM Provider]
  BE --> JM[JMeter / Gatling]
  BE --> DB[(MongoDB)]
  JM --> REP[Rapports HTML/JSON]
  FE --> REP
```

### Flux d'exécution

1. **Frontend Angular** — L'utilisateur configure le test de performance (Gatling ou JMeter) via un assistant à étapes.
2. **Backend** — Reçoit la configuration, déclenche l'exécution du moteur approprié (Gatling/JMeter) et enregistre les résultats.
3. **Moteur d'exécution** — Appelle l'API ou le service cible avec la charge configurée.
4. **Rapports** — Le backend génère un rapport HTML interactif stocké sur le serveur, accessible depuis le frontend via un lien direct.
5. **Base de données** — Les métadonnées et statistiques du test sont persistées dans MongoDB.

### Flux spécifique — génération IA JMeter

```mermaid
sequenceDiagram
  participant U as Utilisateur
  participant FE as Frontend Angular
  participant TG as Test Generation Service
  participant LLM as LLM via BAML
  participant BE as Backend JMeter

  U->>FE: Saisit un prompt texte
  FE->>TG: POST /api/performance/test-generation/jmeter
  TG->>LLM: Génère un plan JMeter structuré
  alt Réponse du modèle
    LLM-->>TG: test_plan JSON
  else Erreur / indisponibilité
    TG-->>TG: Fallback local déterministe
  end
  TG-->>FE: test_plan JSON
  FE-->>U: Pré-remplit le formulaire JMeter
  U->>BE: Valide puis lance le test
```

### Principe d’intégration

Le pipeline JMeter historique n’a pas été remplacé.  
Le nouveau module IA sert uniquement à **générer automatiquement les paramètres du plan de test**, tandis que :
- le **backend existant** continue à exécuter JMeter,
- les **rapports** sont générés de la même manière,
- les **résultats** sont toujours persistés dans MongoDB.

---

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

#### Saisie manuelle classique

1. **Protocole** : Sélection du protocole cible.
2. **Détails** : URL/Domaine, Port et identifiants (pour FTP).
3. **Paramètres** : Méthode, Chemin (URI) et corps de requête ou fichier distant (FTP).
4. **Profil de charge** : Nombre d'utilisateurs (threads), temps de montée (ramp-up), durée et nombre de boucles.
5. **Révision** : Validation finale des paramètres.

#### Génération assistée par IA

Une option **« Générer le test avec IA »** est disponible dans l’interface JMeter.

1. L’utilisateur clique sur **Générer le test avec IA**.
2. Il saisit une consigne en langage naturel décrivant le test souhaité.
3. Le frontend appelle le microservice de génération.
4. Les champs du formulaire JMeter sont automatiquement pré-remplis.
5. L’utilisateur peut corriger ou compléter les valeurs.
6. Le test est ensuite lancé via le pipeline JMeter standard.

Exemple de prompt :

```text
Generate a JMeter HTTP test with method GET.
Domain: google.com
Path: /
Protocol: HTTPS
Users: 1
RampUp: 1
Duration: 10 seconds
Loops: 1
No body data.
```

---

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

### Requête génération IA JMeter — `POST /api/performance/test-generation/jmeter`

```json
{
  "prompt": "Generate a JMeter HTTP test with method GET. Domain: google.com Path: / Protocol: HTTPS Users: 1 RampUp: 1 Duration: 10 seconds Loops: 1 No body data."
}
```

### Réponse génération IA JMeter

```json
{
  "status": "success",
  "test_plan": {
    "protocol": "HTTPS",
    "method": "GET",
    "domain": "google.com",
    "path": "/",
    "port": "",
    "nbThreads": "1",
    "rampTime": "1",
    "duration": "10",
    "loop": "1",
    "data": ""
  }
}
```

### Endpoints additionnels du microservice IA

| Endpoint | Méthode | Description |
|----------|---------|-------------|
| `/health` | GET | Vérifie que le microservice de génération est disponible |
| `/api/performance/test-generation/jmeter` | POST | Génère un plan JMeter structuré à partir d’un prompt texte |

---

## Démarrage rapide

### Prérequis
- Docker Desktop
- Java 17 (pour exécution locale)
- JMeter installé localement (si exécution hors Docker - configurer `JMETER_INSTALL_DIR` dans `.env`)
- Une clé API LLM pour la génération IA, exposée via `OPENAI_API_KEY`

### Configuration IA

Ajouter la variable suivante dans l’environnement :

```env
OPENAI_API_KEY=sk-...
```

### Lancement via Docker

```bash
docker compose -f docker-compose-local-test.yml up -d --build
```

L'interface est alors accessible sur [http://localhost:4400](http://localhost:4400).

### Vérification du microservice IA

```bash
curl http://localhost:8090/health
```

Réponse attendue :

```json
{"status":"ok"}
```

---

## Technologies

| Composant | Technologie | Version |
|-----------|-------------|---------|
| Core | Spring Boot | 3.x |
| Performance | Gatling | 3.11.x |
| Performance | JMeter | 5.6.3 |
| IA Test Generation | FastAPI | Python 3.x |
| IA Prompt Orchestration | BAML | selon configuration projet |
| Langage | Java | 17 |
| Frontend | Angular | 14+ |
| Database | MongoDB | latest |

---

## Limites actuelles

- La génération IA JMeter couvre principalement des plans **HTTP simples**.
- Les scénarios complexes multi-étapes ne sont pas encore pris en charge.
- La qualité du résultat dépend de la clarté du prompt saisi.
- Une validation humaine reste nécessaire avant l’exécution.
- En cas d’indisponibilité du modèle, un **fallback local** fournit uniquement une interprétation minimale du prompt.

## Perspectives

- Étendre la génération à des scénarios JMeter plus complexes.
- Ajouter des validations métier sur les paramètres générés.
- Conserver un historique des prompts et des plans générés.
- Étendre le principe à d’autres outils de performance, comme **Gatling**.