# Service de tests Selenium - TAF

Microservice Spring Boot permettant l'exécution automatisée de tests d'interfaces web via Selenium WebDriver.

## Vue d'ensemble

Ce service expose une API REST pour exécuter des scénarios de tests Selenium configurables. Il utilise Chrome en mode headless dans un environnement Docker pour garantir la reproductibilité des tests.

**Version Selenium** : 4.19.1  
**Framework** : Spring Boot 2.7  
**Port** : 8090  
**Langage** : Java 17

## Architecture

Le service s'intègre dans l'écosystème TAF (Test Automation Framework) et communique via HTTP avec les autres composants (backend, frontend, etc.).

## Sommaire
- [[Architecture]]
- [[Installation]]
- [[Configuration]]
- [[API REST]]
- [[Actions Selenium]]
- [[Structure du code]]
- [[Docker et déploiement]]
- [[Améliorations possibles]]

---

---FILE: Architecture.md---
# Architecture

## Structure du projet

```
selenium/
├── src/
│   ├── main/
│   │   ├── java/ca/etsmtl/selenium/
│   │   │   ├── requests/
│   │   │   │   ├── SeleniumApplication.java    # Point d'entrée Spring Boot
│   │   │   │   ├── UseSelenium.java            # Contrôleur REST principal
│   │   │   │   └── payload/request/
│   │   │   │       ├── SeleniumCase.java       # Modèle: cas de test
│   │   │   │       ├── SeleniumAction.java     # Modèle: action unitaire
│   │   │   │       └── SeleniumResponse.java   # Modèle: réponse
│   │   └── resources/
│   │       ├── application.yml                 # Configuration Spring
│   │       └── chromedriver                    # Driver Chrome (legacy)
│   └── test/                                   # Tests unitaires
├── Dockerfile                                  # Image Docker
├── docker-compose.yml                          # Orchestration locale
└── pom.xml                                     # Dépendances Maven
```

## Composants clés

### SeleniumApplication.java
Classe principale Spring Boot. Point d'entrée de l'application.

### UseSelenium.java
Contrôleur REST exposant l'endpoint `/microservice/selenium/test`. 

**Responsabilités** :
- Initialisation du WebDriver Chrome
- Exécution séquentielle des actions Selenium
- Gestion des erreurs et timeouts
- Finalisation du test et fermeture du driver

### Modèles de données

**SeleniumCase** : Représente un scénario de test complet
- `case_id` : Identifiant du cas
- `caseName` : Nom du scénario
- `actions` : Liste d'actions à exécuter

**SeleniumAction** : Représente une action unitaire
- `action_type_id` : ID du type d'action (1-17)
- `action_type_name` : Nom de l'action
- `object` : Élément cible (name attribute)
- `input` : Valeur d'entrée
- `target` : Cible secondaire (URL, titre, etc.)

**SeleniumResponse** : Résultat de l'exécution
- `case_id` : ID du cas exécuté
- `success` : Boolean indiquant le succès
- `duration` : Durée d'exécution (ms)
- `timestamp` : Timestamp Unix
- `output` : Message d'erreur si échec

## Flux d'exécution

1. Réception de la requête POST avec un `SeleniumCase`
2. Initialisation de Chrome avec options headless
3. Boucle sur les `SeleniumAction` :
   - Exécution de l'action selon son `action_type_id`
   - En cas d'erreur : arrêt et retour de réponse d'échec
4. Finalisation : fermeture du driver et retour de la réponse

---

---FILE: Installation.md---
# Installation

## Prérequis

- **Docker** et **Docker Compose**

## Démarrage

### Lancer l'environnement complet

```bash
cd selenium-test-Service
docker compose up
```

### Forcer le rebuild

```bash
docker compose up --build --force-recreate
```

Le service sera accessible sur **http://localhost:8090**

## Vérification

```bash
curl http://localhost:8090/microservice/selenium/all
```

Réponse attendue : `Bienvenue au TAF.`

---

---FILE: Configuration.md---
# Configuration

## Fichier application.yml

Situé dans `selenium/src/main/resources/application.yml` :

```yaml
server:
  port: 8090

logging:
  level:
    web: DEBUG
```

**Paramètres** :
- `server.port` : Port d'écoute du service (8090)
- `logging.level.web` : Niveau de log pour les requêtes HTTP

## Variables d'environnement

Le fichier `.docker_config.env` contient :

```dotenv
SELENIUM_URL=http://selenium
SELENIUM_PORT=8090
SELENIUM_VERSION=0.0.1
REGISTRY_BASE=myregistry
```

Ces variables sont utilisées par le `docker-compose.yml` parent.

## Options Chrome

Dans `UseSelenium.java`, le navigateur est configuré avec :

```java
ChromeOptions options = new ChromeOptions();
options.setBinary(chromePath);              // Chemin vers Chrome
options.addArguments("--no-sandbox");       // Désactive sandbox
options.addArguments("--headless=new");     // Mode headless
options.addArguments("--disable-dev-shm-usage");
options.addArguments("--disable-gpu");
options.addArguments("--remote-allow-origins=*");
options.addArguments("--window-size=1920x1080");
```

### Détection automatique de Chrome

Le service vérifie les chemins suivants dans l'ordre :

1. `/usr/bin/google-chrome`
2. `/usr/bin/google-chrome-stable`
3. `/usr/bin/chromium`
4. `/usr/bin/chromium-browser`

Si aucun n'est trouvé, une exception est levée.

## Selenium Manager

Depuis Selenium 4.x, le **Selenium Manager** télécharge et gère automatiquement ChromeDriver. Aucune configuration manuelle n'est nécessaire.

---

---FILE: API REST.md---
# API REST

## Endpoints

### POST /microservice/selenium/test

Exécute un scénario de test Selenium.

**URL complète** : `http://localhost:8090/microservice/selenium/test`

**Headers** :
```
Content-Type: application/json
```

**Body** :
```json
{
  "case_id": 1,
  "caseName": "Test de connexion",
  "actions": [
    {
      "action_id": 1,
      "action_type_id": 1,
      "action_type_name": "goToUrl",
      "object": "",
      "input": "https://example.com",
      "target": ""
    },
    {
      "action_id": 2,
      "action_type_id": 2,
      "action_type_name": "FillField",
      "object": "username",
      "input": "testuser",
      "target": ""
    },
    {
      "action_id": 3,
      "action_type_id": 6,
      "action_type_name": "Click",
      "object": "submit",
      "input": "",
      "target": ""
    }
  ]
}
```

**Réponse succès** :
```json
{
  "case_id": 1,
  "caseName": "Test de connexion",
  "seleniumActions": [...],
  "success": true,
  "timestamp": 1707868800,
  "duration": 2345,
  "output": null
}
```

**Réponse échec** :
```json
{
  "case_id": 1,
  "caseName": "Test de connexion",
  "success": false,
  "timestamp": 1707868800,
  "duration": 1523,
  "output": "Text of message is 'Error' instead of 'Success'"
}
```

### GET /microservice/selenium/all

Endpoint de santé / test de connectivité.

**URL** : `http://localhost:8090/microservice/selenium/all`

**Réponse** :
```
Bienvenue au TAF.
```

## Codes d'erreur

Le service retourne toujours un statut HTTP 200, mais le champ `success` dans la réponse indique le résultat réel du test.

---

---FILE: Actions Selenium.md---
# Actions Selenium supportées

Le service supporte **17 types d'actions** identifiées par `action_type_id`.

## Actions de navigation

### 1. goToUrl
Navigue vers une URL.

**Paramètres** :
- `input` : URL cible

**Exemple** :
```json
{
  "action_type_id": 1,
  "action_type_name": "goToUrl",
  "input": "https://example.com"
}
```

### 16. RedirectLink
Navigue vers une URL et vérifie la redirection.

**Paramètres** :
- `target` : URL attendue après redirection

## Actions sur les champs

### 2. FillField
Remplit un champ texte.

**Paramètres** :
- `object` : Attribut `name` du champ
- `input` : Valeur à saisir

### 5. Clear
Vide un champ texte.

**Paramètres** :
- `object` : Attribut `name` du champ

### 15. GenericInput
Similaire à FillField, vide puis remplit.

**Paramètres** :
- `object` : Attribut `name` du champ
- `input` : Valeur à saisir

## Actions de clic

### 6. Click
Clique sur un élément.

**Paramètres** :
- `object` : Attribut `name` de l'élément

## Actions de vérification

### 3. GetAttribute
Vérifie la valeur d'un attribut HTML.

**Paramètres** :
- `target` : Élément à vérifier
- `object` : Nom de l'attribut
- `input` : Valeur attendue

### 4. GetPageTitle
Vérifie le titre de la page.

**Paramètres** :
- `target` : Titre attendu

### 7. isDisplayed
Vérifie qu'un élément est affiché.

**Paramètres** :
- `object` : Attribut `name` de l'élément

### 8. VerifyText
Vérifie le texte d'un élément.

**Paramètres** :
- `object` : Attribut `name` de l'élément
- `input` : Texte attendu

## Actions sur formulaires

### 9. SelectDropdown
Sélectionne une option dans un menu déroulant.

**Paramètres** :
- `object` : Attribut `name` du select
- `input` : Texte visible de l'option

### 11. ToggleCheckbox
Coche ou décoche une case.

**Paramètres** :
- `object` : Attribut `name` de la checkbox
- `input` : "check" ou "uncheck"

### 12. SelectRadio
Sélectionne un bouton radio.

**Paramètres** :
- `object` : Attribut `name` du radio

### 13. FileUpload
Téléverse un fichier.

**Paramètres** :
- `object` : Attribut `name` de l'input file
- `input` : Chemin absolu du fichier

## Actions avancées

### 10. HoverOver
Survole un élément.

**Paramètres** :
- `object` : Attribut `name` de l'élément

### 14. JSAlert
Accepte une alerte JavaScript.

**Paramètres** : aucun

### 17. CallCase (non implémenté)
Appel d'un sous-scénario. Nécessite une base de données.

## Stratégie de localisation

**Toutes les actions** utilisent `By.name()` pour localiser les éléments. L'attribut HTML `name` doit donc être présent sur les éléments cibles.

**Exemple HTML** :
```html
<input type="text" name="username" />
<button name="submit">Se connecter</button>
```

## Gestion des erreurs

En cas d'échec d'une action :
1. L'exécution s'arrête immédiatement
2. Le driver est fermé
3. Une réponse avec `success: false` et un message d'erreur est retournée

---

---FILE: Structure du code.md---
# Structure du code

## Package principal

`ca.etsmtl.selenium.requests`

### SeleniumApplication.java

```java
@SpringBootApplication
public class SeleniumApplication {
    public static void main(String[] args) {
        SpringApplication.run(SeleniumApplication.class, args);
    }
}
```

Point d'entrée standard Spring Boot.

### UseSelenium.java

Contrôleur REST principal.

**Annotations** :
- `@CrossOrigin(origins = "*")` : Autorise CORS
- `@RestController` : Indique un contrôleur REST
- `@RequestMapping("/microservice/selenium")` : Préfixe des routes

**Méthodes clés** :

#### testWithSelenium()
```java
@PostMapping("/test")
public SeleniumResponse testWithSelenium(@RequestBody SeleniumCase seleniumCase)
```

Logique principale :
1. Détection du binaire Chrome
2. Configuration ChromeOptions
3. Initialisation ChromeDriver
4. Boucle `switch/case` sur `action_type_id`
5. Finalisation via `finalizeTest()`

#### finalizeTest()
```java
private SeleniumResponse finalizeTest(
    WebDriver driver,
    SeleniumResponse response,
    long startTime,
    boolean success,
    String output)
```

Méthode utilitaire pour :
- Fermer proprement le WebDriver
- Calculer la durée totale
- Construire la réponse finale

#### allAccess()
```java
@GetMapping("/all")
public String allAccess()
```

Endpoint de test retournant "Bienvenue au TAF."

## Modèles de données

### SeleniumCase.java

```java
@Data
public class SeleniumCase {
    public int case_id;
    public String caseName;
    public List<SeleniumAction> actions;
}
```

### SeleniumAction.java

```java
@Data
public class SeleniumAction {
    int action_id;
    int action_type_id;
    String action_type_name;
    String object;
    String input;
    String target;
}
```

### SeleniumResponse.java

```java
@Data
public class SeleniumResponse implements Serializable {
    public int case_id;
    public String caseName;
    public List<SeleniumAction> seleniumActions;
    public boolean success;
    public long timestamp;
    public long duration;
    public String output;
}
```

**Utilisation de Lombok** : `@Data` génère automatiquement getters, setters, toString, equals, hashCode.

---

---FILE: Docker et déploiement.md---
# Docker et déploiement

## Dockerfile

### Build stage

Compilation du projet dans un container dédié utilisant Maven et Java 17.

### Runtime stage

```dockerfile
FROM eclipse-temurin:17-jdk
WORKDIR /code

# Installation de Google Chrome
RUN apt-get update && apt-get install -y \
    wget gnupg \
    && wget -q -O - https://dl-ssl.google.com/linux/linux_signing_key.pub | gpg --dearmor -o /usr/share/keyrings/google-chrome.gpg \
    && echo "deb [arch=amd64 signed-by=/usr/share/keyrings/google-chrome.gpg] http://dl.google.com/linux/chrome/deb/ stable main" > /etc/apt/sources.list.d/google-chrome.list \
    && apt-get update \
    && apt-get install -y google-chrome-stable \
    && rm -rf /var/lib/apt/lists/*

COPY --from=builder /code/selenium/target/selenium-1.0.0-SNAPSHOT.jar /code/app.jar

EXPOSE 8090
ENTRYPOINT ["java", "-jar", "/code/app.jar"]
```

**Avantages du multi-stage build** :
- Image finale légère (pas d'outils de build)
- Chrome pré-installé et configuré
- Reproductibilité garantie

## Docker Compose

### Environnement complet (root)

Dans `selenium-test-Service/docker-compose.yml` :

```yaml
services:
  selenium:
    image: ${REGISTRY_BASE}/lionel-test-team1-selenium:${SELENIUM_VERSION}
    build:
      context: ./
      dockerfile: ./selenium/Dockerfile
    env_file:
      - .docker_config.env
```

Le service Selenium est déployé avec backend, frontend, MongoDB, etc.

### Environnement isolé (selenium/)

Dans `selenium-test-Service/selenium/docker-compose.yml` :

```yaml
services:
  selenium:
    image: ${REGISTRY_BASE}/lionel-test-team1-selenium:${SELENIUM_VERSION}
    environment:
      SELENIUM_URL: ${SELENIUM3_URL}
      SELENIUM_PORT: ${SELENIUM3_PORT}
```

Configuration pour exécution autonome du service Selenium.

## Lancement

### Développement local
```bash
docker compose up selenium
```

### Production
```bash
docker compose up -d
```

Le flag `-d` lance en mode détaché (background).

## Vérification

```bash
# Vérifier les logs
docker compose logs -f selenium

# Tester l'endpoint
curl http://localhost:8090/microservice/selenium/all
```

---

---FILE: Améliorations possibles.md---
# Améliorations possibles

## Stratégies de localisation

**Problème actuel** : Le service utilise uniquement `By.name()` pour localiser les éléments.

**Amélioration** : Supporter plusieurs stratégies de localisation :
- `By.id()`
- `By.cssSelector()`
- `By.xpath()`
- `By.className()`

**Implémentation** : Ajouter un champ `locatorStrategy` dans `SeleniumAction`.

```json
{
  "action_type_id": 2,
  "locatorStrategy": "cssSelector",
  "object": "#username",
  "input": "testuser"
}
```

## Gestion des attentes explicites

**Problème actuel** : Utilisation d'attentes implicites génériques (`implicitlyWait`).

**Amélioration** : Utiliser `WebDriverWait` et `ExpectedConditions` pour chaque action.

```java
WebDriverWait wait = new WebDriverWait(driver, Duration.ofSeconds(10));
wait.until(ExpectedConditions.elementToBeClickable(By.name("submit")));
```

**Bénéfices** : Tests plus robustes et rapides.

## Support des iframes

**Problème actuel** : Aucune gestion des iframes.

**Amélioration** : Ajouter une action `SwitchToFrame` et `SwitchToDefaultContent`.

```java
case 18: // SwitchToFrame
    driver.switchTo().frame(seleniumAction.getObject());
    break;
```

## Capture d'écran sur échec

**Problème actuel** : Aucune capture d'écran en cas d'erreur.

**Amélioration** : Capturer et retourner une image base64 dans la réponse.

```java
TakesScreenshot screenshot = (TakesScreenshot) driver;
String base64 = screenshot.getScreenshotAs(OutputType.BASE64);
response.setScreenshot(base64);
```

## Pool de WebDrivers

**Problème actuel** : Chaque test crée et détruit un driver, ce qui est coûteux.

**Amélioration** : Implémenter un pool de drivers réutilisables pour améliorer les performances.

## Exécution parallèle

**Problème actuel** : Les tests s'exécutent séquentiellement.

**Amélioration** : Utiliser `@Async` de Spring pour permettre l'exécution parallèle de plusieurs tests.

## Timeouts configurables

**Problème actuel** : Timeouts hardcodés dans le code.

**Amélioration** : Ajouter des paramètres de timeout dans `SeleniumCase` :

```json
{
  "case_id": 1,
  "timeouts": {
    "implicit": 10,
    "pageLoad": 30,
    "script": 20
  },
  "actions": [...]
}
```

## Support du multi-navigateur

**Problème actuel** : Seul Chrome est supporté.

**Amélioration** : Ajouter Firefox, Edge, Safari via un paramètre `browserType` dans `SeleniumCase`.

## Métriques et monitoring

**Amélioration** : Intégrer Spring Boot Actuator pour exposer :
- Nombre de tests exécutés
- Taux de succès/échec
- Temps d'exécution moyens
- État du service

Endpoint : `/actuator/metrics`

## Logging structuré

**Amélioration** : Remplacer les `System.out.println()` par un vrai logger (SLF4J) avec format JSON pour faciliter l'analyse.

```java
logger.info("Action executed", 
    Map.of("action_type", seleniumAction.getAction_type_name(),
           "duration", actionDuration));
```

## Validation des payloads

**Amélioration** : Ajouter des annotations de validation Jakarta :

```java
@Data
public class SeleniumCase {
    @NotNull
    public int case_id;
    
    @NotBlank
    public String caseName;
    
    @NotEmpty
    public List<SeleniumAction> actions;
}
```

---