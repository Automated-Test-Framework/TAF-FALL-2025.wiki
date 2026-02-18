# Frontend

## Technologies utilisées

- **Framework** : Angular (version non spécifiée dans les fichiers visibles)
- **UI Components** : Angular Material (tables, dialogs, forms, boutons)
- **Routing** : Angular Router
- **HTTP** : HttpClient avec intercepteurs d'authentification
- **Réactivité** : RxJS (Observables, BehaviorSubject)
- **Langages** : TypeScript, HTML, CSS

## Architecture globale

```bash
code-equipe5/frontend/src/app/
├── _helpers/                          # Helpers d'authentification
│   └── auth.interceptor.ts
│
├── _services/                         # Services d'authentification
│   ├── auth.service.ts
│   └── token-storage.service.ts
│
├── models/                            # Modèles de données
│   ├── report.ts
│   └── testmodel2.ts
│
├── login/                             # Composant Login
│   ├── login.component.ts
│   ├── login.component.html
│   └── login.component.css
│
├── register/                          # Composant Register (pages/écrans)
│   └── register.component.*
│
├── home/                              # Composant Home (pages/écrans)
│   └── home.component.*
│
├── profile/                           # Composant Profile (pages/écrans)
│   └── profile.component.*
│
├── board-admin/                       # Composant Board Admin
│   ├── board-admin.component.*
│   └── case-detail-dialog.component.ts
│
├── board-user/                        # Composant Board User
│   └── board-user.component.*
│
├── project/                           # Composant Project
│   └── project.component.*
│
├── interface-test-api/                # Module Test API
│   └── test-api/
│       ├── test-api.component.*
│       ├── add-test-dialog/
│       │   └── add-test-dialog.component.*
│       └── delete-test-dialog/
│           └── delete-test-dialog.component.*
│
├── selenium/                          # Composant Test Selenium
│   └── test-selenium.component.*
│
├── jmeter/                            # Composant JMeter
│   ├── jmeter.component.ts
│   ├── jmeter.component.html
│   └── jmeter.component.css
│
├── gatling/                           # Composant Gatling
│   └── gatling.component.*
│
├── performance-test-api/              # Module Test Performance
│   ├── performance-test-api.module.ts
│   ├── performance-test-api.component.*
│   ├── gatling-api/
│   │   └── gatling-api.component.*
│   └── jmeter-api/
│       └── jmeter-api.component.*
│
├── app.component.ts                   # Composant racine
├── app.component.html
├── app.component.css
├── app.component.spec.ts              # Tests unitaires
│
├── app.module.ts                      # Module principal
├── app-routing.module.ts              # Configuration des routes
│
└── (autres fichiers de configuration)

```

## Explication de chaque dossier 

### **📁 `_helpers/`**

**Rôle** : Utilitaires transversaux, notamment intercepteurs HTTP

**Contenu** :

- `auth.interceptor.ts` : Intercepte les requêtes HTTP pour injecter le token d'authentification (`x-access-token`)
- Critique pour l'authentification. Toutes les requêtes backend passent par cet intercepteur.

---

### **📁 `_services/` - Services d'authentification**

**Rôle** : Couche de services métier et communication avec le backend → authentification et gestion des tokens

- `auth.service.ts` : Gestion authentification (login, register)
- `user.service.ts` : Récupération de données publiques/admin/utilisateur
- `token-storage.service.ts` : Gestion du token et des infos utilisateur en sessionStorage
- `test-api.service.ts` : Logique des tests API (ajout, suppression, exécution, export CSV)
- `performance-test-api.service.ts` : Communication avec backend Gatling

```bash
Utilisateur remplit le formulaire
        ↓
Composant appelle authService.login('jean', 'pass')
        ↓
Service envoie POST à /api/auth/signin
        ↓
API backend reçoit la requête
        ↓
API vérifie les identifiants
        ↓
API retourne {success: true, token: "xyz"} ou une erreur
        ↓
Observable émet la réponse
        ↓
subscribe() reçoit les données
        ↓
Utilisateur est redirigé ou message d'erreur affiché
```

---

### **📁`models/` - Modèles de données (TypeScript interfaces)**

**Rôle** : Définitions TypeScript des structures de données

Essentiel pour comprendre la structure des données manipulées.

📄 **`report.ts`**

- Modèle pour les rapports de tests
- Contient les résultats de tests (passed/failed)

📄 **`testmodel2.ts`**

- Modèle pour les tests API
- Définit la structure d'un test HTTP

---

### **📁 `login/` - Composant de Connexion**

**Rôle** : Gestion inscription et connexion

**Contenu** :

- Formulaires avec validation Angular
- Appel à `AuthService`
- Sauvegarde token via `TokenStorageService`

---

### **📁 `home/`**

**Rôle** : Page d'accueil après connexion

**Contenu** : Affiche un message de bienvenue récupéré du backend via `UserService.getPublicContent()`

---

### **📁 `profile/` - Composant Profil Utilisateur**

Code

`Rôle: Afficher/modifier les informations de l'utilisateur`

- Nécessite une authentification
- Affiche: nom, email, rôle, etc.
- Permet modification du profil

---

### **📁 `board-admin/` & `board-user/`**

**Rôle** : Tableaux de bord spécifiques selon le rôle utilisateur

---

### **📁 `project/`**

**Rôle** : Gestion des projets de test

- Créer/modifier des projets
- Lister les projets de l'utilisateur
- Nécessite authentification (voir `app.component.html`)

---

### **📁 `interface-test-api/test-api/`**

**Rôle** : **Feature principale** - Gestion complète des tests d'API REST

**Contenu** :

- `test-api.component.ts` : Tableau de tests avec Material Table
    - Affichage liste de tests (méthode, URL, statut, temps de réponse)
    - Import/export CSV
    - Lancement des tests via `lunchTests()`
- `add-test-dialog/` : Dialog pour créer un nouveau test (formulaire dynamique)
- `delete-test-dialog/` : Confirmation de suppression
- `error-dialog.component.ts` : Affichage des erreurs API

**Fonctionnalités** :

- Ajout dynamique de headers (clé/valeur)
- Validation URL avec regex
- Exécution parallèle des tests avec `forkJoin`
- Mise à jour automatique de l'UI via `BehaviorSubject`

---

### **📁 `selenium/` - Composant Tests Selenium**

`Rôle: Tester une application web avec Selenium`

- Tests d'automatisation UI
- Test des éléments HTML (boutons, inputs, etc.)
- Scénarios de test complets

---

### **📁 `jmeter/` & `gatling/`**

**Rôle** : Interfaces de configuration pour tests de charge

**Contenu** :

- `jmeter.component.html` : Formulaire HTML natif (POST vers backend)
    - Paramètres : nbUsers, rampUpPeriod, loopCount, protocol, serverName, port, method, path
- `gatling.component.ts` : Composant Angular (logique via `PerformanceTestApiService`)

**Note** : JMeter utilise un formulaire HTML classique sans Angular (approche différente du reste de l'app).

---

### **📁 `performance-test-api/` - Module Tests Performance (API)**

Code

`Rôle: Tester les performances via API`

**Structure:**

**Différence avec `jmeter/` et `gatling/`:**

- Ceux-ci utilisent les formulaires
- Celui-ci utilise des appels API

---

## **Point d'entrée et flux principal**

### **Fichier de démarrage**

**`app.module.ts`** est le module racine qui :

1. Déclare tous les composants
2. Importe les modules Angular (Forms, HttpClient, Material, BrowserAnimations)
3. Configure les providers (notamment `authInterceptorProviders`)
4. Bootstrappe `AppComponent`

---

### **Initialisation de l'application**

**`app.component.ts`** (composant racine) :

**Flux d'authentification** :

1. Utilisateur navigue vers `/login`
2. `LoginComponent` appelle `AuthService.login()`
3. Backend retourne token + infos utilisateur
4. `TokenStorageService` sauvegarde dans sessionStorage
5. `AuthInterceptor` injecte automatiquement le token dans toutes les requêtes HTTP
6. Redirection vers `/home` (route par défaut)

---

**Routage principal (app-routing.module.ts)**
```javascript
const routes: Routes = [
  { path: '', redirectTo: 'home', pathMatch: 'full' }, // Redirection racine
  { path: 'home', component: HomeComponent },
  { path: 'login', component: LoginComponent },
  { path: 'register', component: RegisterComponent },
  { path: 'profile', component: ProfileComponent },
  { path: 'user', component: BoardUserComponent },      // Espace utilisateur
  { path: 'admin', component: BoardAdminComponent },    // Espace admin
  { path: 'project', component: ProjectComponent },
  { path: 'test-api', component: TestApiComponent },    // Tests API REST
  { path: 'test-selenium', component: TestSeleniumComponent },
  { path: 'jmeter', component: JmeterComponent },
  { path: 'gatling', component: GatlingComponent },
  { path: 'performance-test-api', component: PerformanceTestApiComponent }];
```

## Guide rapide de prise en main**

### **Par quoi commencer ?**

**Parcours recommandé** :

1. **Comprendre le flux d'authentification** (30 min)
    - Lire `app.component.ts` (logique d'initialisation)
    - Examiner `auth.service.ts` (méthodes login/register)
    - Vérifier `token-storage.service.ts` (stockage session)
    - Tester `auth.interceptor.ts` (injection token)
2. **Explorer la feature principale** (1h)
    - Ouvrir `interface-test-api/test-api/test-api.component.ts`
    - Suivre le flux : `addTest()` → `saveForm()` → `TestApiService.addTestOnList()`
    - Analyser `lunchTests()` (exécution des tests)
    - Comprendre `models/testmodel2.ts` (structure de données)
3. **Étudier le routing** (15 min)
    - Lire `app-routing.module.ts` (routes disponibles)
    - Identifier les composants de navigation
4. **Tester l'application** (1h)
    - Lancer `ng serve`
    - S'inscrire (`/register`)
    - Ajouter un test API (`/test-api`)
    - Exporter/importer CSV

---

### **Concepts clés à comprendre**

1. **Authentification par token**
    - Token stocké en `sessionStorage`
    - Injection automatique via intercepteur HTTP
    - Gestion des rôles (`ROLE_ADMIN`, `ROLE_USER`)
2. **Reactive Programming (RxJS)**
    - `BehaviorSubject` pour état partagé (liste de tests)
    - `Observable` pour appels API asynchrones
    - `forkJoin` pour exécution parallèle
3. **Angular Material**
    - `MatDialog` pour popups
    - `MatTable` pour tableaux
    - `MatFormField` pour formulaires
4. **Gestion d'état local**
    - Pas de NgRx/Store
    - État géré dans services via `BehaviorSubject`
    - Communication parent-enfant via `@Input/@Output` (non visible dans les extraits)
5. **Import/Export CSV**
    - Export : Génération manuelle de CSV via `Blob`
    - Import : Parsing manuel (logique tronquée dans le code visible)