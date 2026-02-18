# Backend

## Technologies utilisées

* Spring Boot 3.x
* Spring Data MongoDB
* Spring Security (JWT)
* Eureka Client pour la découverte de services
* SpringDoc (OpenAPI/Swagger)
* WebFlux pour la communication réactive entre microservices

## Architecture technique

```bash
src/main/java/ca/etsmtl/taf/
├── TestAutomationFrameworkApplication.java    # Point d'entrée avec @SpringBootApplication
├── entity/                                    # Modèles de données MongoDB
│   ├── User.java                              # Utilisateur système
│   ├── Role.java & ERole.java                 # Gestion des rôles (USER/ADMIN)
│   ├── Project.java                           # Projet de test
│   ├── TestUser.java                          # Utilisateur métier
│   ├── TestPlan.java                          # Plan de test
│   ├── TestSuite.java                         # Suite de test
│   ├── TestCase.java                          # Cas de test
│   └── TestStep.java                          # Étape de test
├── repository/                                # Couche d'accès données
│   ├── UserRepository.java                    # CRUD utilisateurs
│   └── ProjectRepository.java                 # CRUD projets
├── controller/                                # Contrôleurs REST
│   ├── TestController.java                    # API de test basique
│   └── TestApiController.java                 # Proxy microservices
├── security/                                  # Configuration sécurité/JWT
│   ├── WebSecurityConfig.java                 # Config sécurité globale
│   ├── jwt/                                   
│   │   ├── JwtUtils.java                      # Utilitaires JWT
│   │   ├── AuthTokenFilter.java               # Filtre validation token
│   │   └── AuthEntryPointJwt.java             # Point d'entrée erreurs auth
│   └── services/
│       ├── UserDetailsImpl.java               # Implémentation UserDetails
│       └── UserDetailsServiceImpl.java        # Service chargement utilisateur
├── config/                                    # Configurations Spring
│   └── DevCorsConfiguration.java              # Configuration CORS développement
├── payload/request/                           # DTOs de requête
│   └── TestApiRequest.java                    # DTO requêtes API test
├── apiCommunication/                          # Communication inter-services
│   └── SeleniumServiceRequester.java          # Client Selenium service
└── eureka/                                    # Utilitaires Eureka
    └── EurekaItem.java                        # Découverte services
```

## Explication des dossiers

### **📁`Controller/` - Routes disponibles**

**TestController** (`/api/test`) :

- `GET /all` : Accès public, retourne message de bienvenue
- `GET /user` : Accès USER/ADMIN, contenu utilisateur
- `GET /admin` : Accès ADMIN uniquement, tableau de bord admin

**TestApiController** (`/api/testapi`) :

- `POST /checkApi` : Proxy vers microservice externe pour validation API
    - Prend un `TestApiRequest` (method, apiUrl, statusCode, input, expectedOutput)
    - Utilise HttpClient Java 11+ pour communication
    - Configure via `taf.app.testAPI_url` et `taf.app.testAPI_port`
 
---

### **📁`Service/`**

- **Absence notable** : Pas de couche Service explicite détectée
- Communication directe Repository ↔ Controller
- `SeleniumServiceRequester` utilise WebClient pour communication réactive
- `UserDetailsServiceImpl` pour authentification Spring Security

---

### **📁`Repositories/`**

- `UserRepository` : `findByUsername()`, `existsByUsername()`, `existsByEmail()`
- `ProjectRepository` : `findByName()` + méthodes CRUD héritées
- Tous étendent `MongoRepository<Entity, String>`

---

### **📁`Models/Entities/` - Hiérarchie détaillée**

- `User` : id, username, email, password, fullName + Set<Role>
- `Role` : id, name (ERole.ROLE_USER | ROLE_ADMIN)
- `Project` : id, name, description, dates + owner (TestUser)
- `TestUser` : id + références vers User et Set<Project>
- `TestPlan` : id, name, description + références Project, TestUser + status, priority
- `TestSuite` : id, name, description + référence TestPlan + status, priority
- `TestCase` : id, name, description + références TestSuite ET TestPlan + priority, status
- `TestStep` : id, name, description + référence TestCase + status

---
### 📁`Relations MongoDB`

- Utilisation intensive de `@DBRef` pour relations entre documents
- Audit automatique via `@CreatedDate`, `@CreatedBy`, `@EnableMongoAuditing`
- Collections préfixées "t_" (t_project, t_test_plan, etc.)

---

## Flux principal d'une requête

### Traitement HTTP typique - Étapes détaillées

1. **Point d'entrée :** `@RestController` reçoit requête HTTP
2. **Filtrage sécurité :** `AuthTokenFilter.doFilterInternal()`
    - Parse header "Authorization: Bearer {token}"
    - Valide JWT via `JwtUtils.validateJwtToken()`
    - Charge `UserDetails` via `UserDetailsServiceImpl`
    - Place Authentication dans SecurityContext
3. **Autorisation :** `@PreAuthorize("hasRole('USER') or hasRole('ADMIN')")`
4. **Validation :** `@Valid` déclenche validation Jakarta sur `TestApiRequest`
5. **Traitement métier :**
    - **TestController** : Retour direct de String
    - **TestApiController** : Construction URI + HttpClient vers microservice
6. **Réponse :** Sérialisation JSON automatique

---

### Gestion des exceptions - Points spécifiques







