# README-Full — Bible de l’infrastructure & du pipeline (TAF / MGL805 Équipe 7)

Dernière mise à jour: 2026-02-12 (UTC)  
Contexte: Déploiement d’une solution TAF (microservices) sur AWS, avec Jenkins pour CI/CD, et intégration d’analyse statique CodeQL.

Ce document est conçu pour qu’une **autre équipe** puisse reprendre le travail **sans contexte**:

- infrastructure AWS
- déploiement applicatif
- CI/CD Jenkins
- problèmes rencontrés + solutions
- améliorations futures (DevSecOps mature)

---

## 1) Résumé exécutif

- Deux instances EC2 dans **Canada (Central)**:
  - Jenkins: orchestration CI (pipelines, CodeQL, artefacts)
  - TAF: exécution de la stack applicative via Docker Compose
- Le déploiement “démo” est opérationnel:
  - conteneurs up + services healthy
  - accès web possible quand les règles de sécurité (ports) sont correctement configurées

---

## 2) Architecture détaillée

### 2.1 Inventaire EC2

| Rôle    | Instance ID         | Type           | IPv4 publique  | IPv4 privée   | Subnet                   | Security Group  |
| ------- | ------------------- | -------------- | -------------- | ------------- | ------------------------ | --------------- |
| Jenkins | i-0d9998541fc684a1a | m7i-flex.large | 35.182.244.227 | 172.31.3.96   | subnet-065a266844d2f2e12 | launch-wizard-5 |
| TAF     | i-0a119bd80f610c688 | m7i-flex.large | 3.96.186.61    | 172.31.21.242 | subnet-0e50d4e7a7ffd3525 | launch-wizard-1 |

### 2.2 Réseau & sécurité

- VPC: **vpc-0368aa89418f0eca8**
- Subnets:
  - Jenkins: **subnet-0605a266844df2f2e**
  - TAF: **subnet-0e80d4f20a7ffd325**
- Security Groups:
  - Jenkins: **launch-wizard-1**
  - TAF: **launch-wizard-1**

Bonnes pratiques recommandées:

- ouvrir uniquement SSH (22) sur “My IP”
- exposer HTTP/HTTPS (80/443) au lieu d’une multitude de ports applicatifs
- si plusieurs ports sont nécessaires pour une démo, limiter la source à “My IP” et retirer après la démo

---

## 3) Déploiement applicatif (TAF)

### 3.1 Docker Compose: rôle et fonctionnement

**Ce que fait `docker compose up -d --build`:**

- lit la définition de services du fichier YAML
- construit les images locales (si `build:` présent)
- télécharge les images externes (Docker Hub) si `image:` et non présentes localement
- crée le réseau, les volumes, applique les variables d’environnement
- démarre les conteneurs et exécute les `healthcheck`

### 3.2 Services déployés et ports

| Composant         | Container          | Port hôte | Port conteneur |
| ----------------- | ------------------ | --------- | -------------- |
| Gateway           | taf-gateway        | 8080      | 8080           |
| Auth              | taf-auth           | 8081      | 8080           |
| User              | taf-user           | 8082      | 8080           |
| Backend team1     | taf-backend-team1  | 8083      | 8080           |
| Backend team2     | taf-backend-team2  | 8084      | 8080           |
| Backend team3     | taf-backend-team3  | 8085      | 8080           |
| Registry (Eureka) | taf-registry       | 8761      | 8761           |
| Frontend team1    | taf-frontend-team1 | 4200      | 80             |
| Frontend team2    | taf-frontend-team2 | 4300      | 80             |
| Frontend team3    | taf-frontend-team3 | 4400      | 80             |
| Adminer           | taf-adminer        | 8090      | 8080           |
| Mongo Express     | taf-mongo-express  | 8091      | 8081           |
| MongoDB           | taf-mongodb        | 27017     | 27017          |
| MySQL             | taf-mysql          | 3306      | 3306           |
| Selenium team1    | taf-selenium-team1 | 4444,7900 | 4444,7900      |
| Selenium team2    | taf-selenium-team2 | 4445,7901 | 4444,7900      |
| Selenium team3    | taf-selenium-team3 | 4446,7902 | 4444,7900      |

### 3.3 Commandes utiles

- Voir l’état:
  - `docker compose -f docker-compose-local-test.yml ps`
- Logs:
  - `docker logs --tail=200 <container>`
- Redéployer (sans rebuild complet):
  - `docker compose -f docker-compose-local-test.yml up -d`
- Arrêter:
  - `docker compose -f docker-compose-local-test.yml down`
- Nettoyage espace disque:
  - `docker system df`
  - `docker system prune -af` (attention: supprime images inutilisées)

---

## 4) CI/CD avec Jenkins (objectif: simple + efficace)

### 4.1 Stratégie CI

- Jenkins Multibranch Pipeline:
  - auto-découverte des branches/PR
  - pipeline as code via `Jenkinsfile`
- Étapes typiques:
  - checkout
  - build
  - tests
  - CodeQL
  - publication d’artefacts

### 4.2 CodeQL: comment l’utiliser comme “gate”

- Produire un résultat exploitable (SARIF / rapports)
- Définir un seuil (ex.: “0 critical/high”)
- Si seuil dépassé: pipeline échoue → CD bloqué

---

## 5) Facturation / budgets / gouvernance des coûts

- Mise en place de budgets AWS avec alertes:
  - 85% du budget
  - 100% réel
  - 100% prévisionnel
- Recommandation d’actions automatiques (si souhaité):
  - SNS email → notification
  - EventBridge/Lambda → stop instances non critiques
  - Tagging + Cost Explorer pour attribuer les coûts à l’équipe/projet

---

## 6) Incidents et difficultés rencontrées

### 6.1 Accès SSH / clés

- Erreur: fichier PEM introuvable ou mauvais nom → `Permission denied (publickey)`
- Fix: utiliser le bon fichier + `chmod 400`

### 6.2 Espace disque insuffisant lors du pull/build

- Erreur `no space left on device` lors d’extraction d’images
- Fix: augmenter EBS (observé ensuite: `/dev/root` ~96G)

### 6.3 Services “unhealthy” alors que l’app fonctionne

- Cause: healthcheck qui cible `/` protégé → **401**
- Fix: healthcheck sur endpoint 200 (ex.: Swagger UI)
- Résultat: `taf-auth` et `taf-user` deviennent “healthy”

### 6.4 Web accessible depuis l’EC2 mais pas depuis un autre PC

- Cause la plus fréquente: **Inbound rules** du Security Group
- Fix: ouvrir ports requis ou utiliser un tunnel SSH

---

## 7) Démonstration (si applicable)

Points démontrés (observés):

- déploiement complet via Docker Compose sur l’EC2 TAF
- disponibilité des microservices + registry + frontends
- validation “health” des services après correction healthcheck

---

## 8) Améliorations futures (évolution réaliste du projet)

---

### 🔁 8.1. Améliorer la gestion des mises à jour applicatives

Actuellement :

- En cas de problème, on peut être tenté d’utiliser :
  
  `git reset --hard origin/dev`

- Ou de supprimer/recréer manuellement des conteneurs

👉 Meilleure approche progressive :

- Toujours pousser les correctifs via PR

- Relancer proprement les conteneurs :

`docker compose down docker compose up -d --build`

Ou seulement le service concerné :

`docker compose up -d --build backend-team1`

Cela évite :

- Les pertes d’état

- Les divergences locales

- Les incohérences Git

---

### 📦 8.2. Standardiser la reconstruction des conteneurs

Plutôt que corriger à la main :

- Ajouter un script `deploy.sh`

- Ajouter un `Makefile`

- Documenter un workflow clair

Exemple :

`./deploy.sh`

Contenu :

`git pull docker compose down docker compose up -d --build`

Simple, propre, reproductible.

---

### 🔐 8.3. Améliorer progressivement la sécurité

Sans aller directement vers Terraform/CDK :

- Ne pas exposer tous les ports publiquement

- Restreindre les Security Groups à certaines IP

- Ne pas utiliser les credentials par défaut en production

- Séparer Jenkins et TAF avec règles réseau plus strictes

---

### 📊 8.4. Améliorer la visibilité

Actuellement :

- Logs visibles via `docker logs`

Amélioration progressive :

- Centraliser les logs Docker

- Ajouter des healthchecks cohérents

- Ajouter monitoring CloudWatch plus tard

---

### 📦 8.5. Améliorer la gestion des images

Aujourd’hui :

- Images buildées directement sur EC2

Étape suivante raisonnable :

- Build via Jenkins

- Push vers Docker Hub privé ou ECR

- Pull depuis EC2 TAF

Sans forcément aller vers blue/green tout de suite.

---

### 🔑 8.6. Gestion des secrets

Actuellement :

- Secrets probablement en variables d’environnement

Amélioration :

- Fichier `.env` non versionné

- Séparation config DEV / PROD

- Éventuellement SSM plus tard

## 9) Annexes — Documents sources (dump)

Les sections suivantes reproduisent / rassemblent les documents fournis dans le dépôt de travail.

---

### Annexe A — DEPLOYMENT-GUIDE.md

# Guide de Déploiement Jenkins - Configuration Complète

## ✅ Commande Docker Run Actuelle

Votre commande actuelle:

```bash
docker run -d \
  --name jenkins \
  --restart unless-stopped \
  -p 8080:8080 \
  -p 50000:50000 \
  -v jenkins_home:/var/jenkins_home \
  -v /var/run/docker.sock:/var/run/docker.sock \
  jenkins-ssh:local
```

## 🔄 Mise à Jour avec le Nouveau Dockerfile

### Étape 1: Arrêter et supprimer le conteneur actuel

```bash
docker stop jenkins
docker rm jenkins
```

### Étape 2: Construire la nouvelle image

```bash
# Aller dans le répertoire contenant le nouveau Dockerfile
cd /path/to/dockerfile/directory

# Construire l'image avec le tag jenkins-ssh:local
docker build -t jenkins-ssh:local .
```

### Étape 3: Redémarrer Jenkins avec la nouvelle image

```bash
docker run -d \
  --name jenkins \
  --restart unless-stopped \
  -p 8080:8080 \
  -p 50000:50000 \
  -v jenkins_home:/var/jenkins_home \
  -v /var/run/docker.sock:/var/run/docker.sock \
  jenkins-ssh:local
```

## 🔍 Vérifications Post-Déploiement

### 1. Vérifier que le conteneur est en cours d'exécution

```bash
docker ps | grep jenkins
```

Sortie attendue:

```
CONTAINER ID   IMAGE               STATUS          PORTS
xxxxx          jenkins-ssh:local   Up 2 minutes    0.0.0.0:8080->8080/tcp, 0.0.0.0:50000->50000/tcp
```

### 2. Vérifier l'installation de Java 21

```bash
docker exec jenkins java -version
```

Sortie attendue:

```
openjdk version "21.0.10" 2026-01-20 LTS
OpenJDK Runtime Environment Temurin-21.0.10+7 (build 21.0.10+7-LTS)
OpenJDK 64-Bit Server VM Temurin-21.0.10+7 (build 21.0.10+7-LTS, mixed mode, sharing)
```

### 3. Vérifier JAVA_HOME

```bash
docker exec jenkins bash -c 'echo $JAVA_HOME'
```

Sortie attendue:

```
/opt/jdk21
```

### 4. Vérifier Python3 (pour le script d'analyse SARIF)

```bash
docker exec jenkins python3 --version
```

Sortie attendue:

```
Python 3.x.x
```

### 5. Vérifier les logs Jenkins

```bash
docker logs jenkins --tail 50
```

Rechercher:

```
Jenkins is fully up and running
```

## 📝 Mise à Jour du Jenkinsfile

### Option 1: Via l'interface Jenkins

1. Accéder à `http://localhost:8080`
2. Aller dans votre projet
3. Cliquer sur "Configure"
4. Remplacer le contenu du Jenkinsfile
5. Sauvegarder

### Option 2: Via Git (recommandé)

```bash
# Dans votre repository local
cd /path/to/your/repo

# Remplacer le Jenkinsfile
cp /path/to/new/Jenkinsfile ./Jenkinsfile

# Commit et push
git add Jenkinsfile
git commit -m "fix: Configure Java 21 for all builds and fix pipeline structure"
git push origin your-branch
```

## 🧪 Test du Pipeline

### 1. Déclencher un build manuellement

```bash
# Via l'interface web
# Ou via CLI si configuré
```

### 2. Surveiller la sortie

Vérifier dans les logs du build que:

- ✅ Stage "Verify toolchain" affiche `JAVA_HOME=/opt/jdk21`
- ✅ Stage "Build (best effort)" compile sans erreur Java 21
- ✅ Stage "CodeQL database + analyze" se termine avec succès
- ✅ Stage "Quality Gate CodeQL" passe (ou échoue proprement avec rapport)

### 3. Exemple de sortie attendue

**Verify toolchain:**

```
+ echo JAVA_HOME=/opt/jdk21
JAVA_HOME=/opt/jdk21
+ java -version
openjdk version "21.0.10" 2026-01-20 LTS
+ javac -version
javac 21.0.10
```

**Build (best effort) - Gradle:**

```
== Gradle build in auth ==
BUILD SUCCESSFUL in 15s
```

**CodeQL database:**

```
=== Creating Java database ===
Initializing database at /var/jenkins_home/workspace/.../codeql-db-java
Running build command: [./codeql-build-java.sh]
Successfully created database at /var/jenkins_home/workspace/.../codeql-db-java
```

## 🐛 Troubleshooting

### Problème: "Cannot find a Java installation"

**Solution:**

```bash
# Vérifier dans le conteneur
docker exec -it jenkins bash
ls -la /opt/jdk21
echo $JAVA_HOME
which java
```

### Problème: Gradle utilise toujours le mauvais JDK

**Solution:**

```bash
# Vérifier dans les logs de build Gradle
# Rechercher "Daemon will be stopped"
# Forcer l'arrêt des daemons existants:
docker exec jenkins bash -c 'cd /var/jenkins_home/workspace/*/auth && ./gradlew --stop'
```

### Problème: Les builds passent mais CodeQL échoue

**Solution:**

```bash
# Augmenter la RAM CodeQL dans Jenkinsfile
CODEQL_RAM = "8192"  # Au lieu de 4096

# Ou vérifier l'espace disque
docker exec jenkins df -h
```

### Problème: Permission denied sur docker.sock

**Solution:**

```bash
# Vérifier les permissions
ls -la /var/run/docker.sock

# Sur l'hôte, ajouter l'utilisateur au groupe docker
sudo usermod -aG docker jenkins

# Ou changer les permissions (moins sécurisé)
sudo chmod 666 /var/run/docker.sock
```

## 📊 Surveillance Continue

### Vérifier l'utilisation des ressources

```bash
docker stats jenkins
```

### Vérifier les logs en temps réel

```bash
docker logs -f jenkins
```

### Accéder au shell du conteneur

```bash
docker exec -it jenkins bash
```

## 🔐 Sécurité

### Backup du volume jenkins_home

```bash
# Créer un backup
docker run --rm \
  -v jenkins_home:/data \
  -v $(pwd):/backup \
  alpine tar czf /backup/jenkins_home_backup_$(date +%Y%m%d).tar.gz /data

# Restaurer un backup
docker run --rm \
  -v jenkins_home:/data \
  -v $(pwd):/backup \
  alpine sh -c "cd /data && tar xzf /backup/jenkins_home_backup_YYYYMMDD.tar.gz --strip 1"
```

### Limiter les ressources (optionnel)

```bash
docker run -d \
  --name jenkins \
  --restart unless-stopped \
  -p 8080:8080 \
  -p 50000:50000 \
  -v jenkins_home:/var/jenkins_home \
  -v /var/run/docker.sock:/var/run/docker.sock \
  --memory="4g" \
  --cpus="2" \
  jenkins-ssh:local
```

## 📈 Optimisations Futures

### 1. Cache Maven Local

```bash
docker run -d \
  --name jenkins \
  --restart unless-stopped \
  -p 8080:8080 \
  -p 50000:50000 \
  -v jenkins_home:/var/jenkins_home \
  -v jenkins_m2:/var/jenkins_home/.m2 \
  -v /var/run/docker.sock:/var/run/docker.sock \
  jenkins-ssh:local
```

### 2. Cache Gradle

Déjà inclus dans `jenkins_home`, mais peut être optimisé avec:

```groovy
// Dans Jenkinsfile
environment {
  GRADLE_USER_HOME = "${WORKSPACE}/.gradle"
}
```

### 3. Cache CodeQL

```bash
# Les packs CodeQL sont déjà mis en cache dans jenkins_home
# Vérifier avec:
docker exec jenkins ls -la /var/jenkins_home/.codeql/packages
```

## ✅ Checklist de Déploiement

- [ ] Arrêter l'ancien conteneur Jenkins
- [ ] Construire la nouvelle image avec le Dockerfile corrigé
- [ ] Démarrer le nouveau conteneur
- [ ] Vérifier Java 21 est installé
- [ ] Vérifier JAVA_HOME est configuré
- [ ] Vérifier Python3 est disponible
- [ ] Mettre à jour le Jenkinsfile dans le repository
- [ ] Déclencher un build test
- [ ] Vérifier que les stages Gradle passent
- [ ] Vérifier que CodeQL s'exécute avec succès
- [ ] Vérifier les artefacts SARIF sont créés
- [ ] Configurer les notifications (optionnel)
- [ ] Créer un backup du volume jenkins_home

## 🎯 Résultat Final Attendu

Après toutes ces étapes, votre pipeline devrait:

1. ✅ Compiler tous les projets Gradle sans erreur
2. ✅ Compiler tous les projets Maven sans erreur
3. ✅ Créer les bases de données CodeQL (Java + JS)
4. ✅ Analyser le code avec CodeQL
5. ✅ Générer les fichiers SARIF
6. ✅ Passer (ou échouer proprement) le Quality Gate
7. ✅ Déployer sur TAF (branche main uniquement)

Bonne chance avec votre déploiement! 🚀

---

### Annexe B — QUICK-REFERENCE.md

# 🚀 Guide Rapide - Commandes Essentielles

## 🔧 Reconstruction et Redémarrage

```bash
# 1. Arrêter et supprimer le conteneur actuel
docker stop jenkins && docker rm jenkins

# 2. Reconstruire l'image (dans le répertoire du Dockerfile)
docker build -t jenkins-ssh:local .

# 3. Redémarrer avec la nouvelle image
docker run -d \
  --name jenkins \
  --restart unless-stopped \
  -p 8080:8080 \
  -p 50000:50000 \
  -v jenkins_home:/var/jenkins_home \
  -v /var/run/docker.sock:/var/run/docker.sock \
  jenkins-ssh:local
```

## ✅ Vérifications Rapides

```bash
# Conteneur en cours d'exécution?
docker ps | grep jenkins

# Java 21 installé?
docker exec jenkins java -version

# JAVA_HOME configuré?
docker exec jenkins bash -c 'echo $JAVA_HOME'

# Python3 disponible?
docker exec jenkins python3 --version

# Logs Jenkins
docker logs jenkins --tail 50

# Shell interactif
docker exec -it jenkins bash
```

## 📝 Mise à Jour du Jenkinsfile

```bash
# Dans votre repository
cp /path/to/new/Jenkinsfile ./Jenkinsfile
git add Jenkinsfile
git commit -m "fix: Configure Java 21 for builds"
git push
```

## 🐛 Debug Rapide

```bash
# Vérifier /opt/jdk21
docker exec jenkins ls -la /opt/jdk21

# Tester javac
docker exec jenkins javac -version

# Arrêter les Gradle daemons
docker exec jenkins bash -c 'cd /var/jenkins_home/workspace/*/auth && ./gradlew --stop'

# Espace disque
docker exec jenkins df -h

# Stats du conteneur
docker stats jenkins
```

## 💾 Backup

```bash
# Backup jenkins_home
docker run --rm \
  -v jenkins_home:/data \
  -v $(pwd):/backup \
  alpine tar czf /backup/jenkins_backup_$(date +%Y%m%d).tar.gz /data
```

## 🔄 Actions d'Urgence

```bash
# Redémarrer Jenkins
docker restart jenkins

# Arrêter Jenkins
docker stop jenkins

# Voir les logs en temps réel
docker logs -f jenkins

# Supprimer et recréer (⚠️ perd les données si pas de volume)
docker stop jenkins
docker rm jenkins
# Puis docker run...
```

## 📊 Vérifier le Build

Après un build Jenkins, chercher dans les logs:

✅ **Succès:**

- `JAVA_HOME=/opt/jdk21`
- `BUILD SUCCESSFUL`
- `Successfully created database at .../codeql-db-java`
- `QUALITY GATE PASSED`

❌ **Échec:**

- `Cannot find a Java installation`
- `BUILD FAILED`
- `Exit status 1`
- `QUALITY GATE FAILED`

## 🎯 URLs Importantes

- Jenkins UI: `http://localhost:8080`
- Build Console: `http://localhost:8080/job/YOUR-JOB/lastBuild/console`
- Configuration: `http://localhost:8080/configure`

## 📞 Aide Rapide

| Problème                | Commande                                                                |
| ----------------------- | ----------------------------------------------------------------------- |
| Java pas trouvé         | `docker exec jenkins ls -la /opt/jdk21`                                 |
| Gradle échoue           | `docker exec jenkins bash -c 'cd workspace/*/auth && ./gradlew --stop'` |
| Logs complets           | `docker logs jenkins > jenkins.log`                                     |
| Espace disque plein     | `docker exec jenkins du -sh /var/jenkins_home/*`                        |
| Permissions docker.sock | `sudo chmod 666 /var/run/docker.sock`                                   |

---

### Annexe C — README-FIXES.md

# Jenkins CI/CD - Corrections et Améliorations

## 🔧 Problèmes Corrigés

### 1. Configuration Java 21

**Problème:** Gradle et Maven ne trouvaient pas l'installation JDK 21.

**Solution:**

- Ajout de `JAVA_HOME=/opt/jdk21` dans les variables d'environnement Jenkins
- Ajout de `/opt/jdk21/bin` au PATH
- Configuration explicite de Gradle avec `-Dorg.gradle.java.home=/opt/jdk21`
- Configuration explicite de Maven avec `JAVA_HOME=/opt/jdk21`

### 2. Structure du Jenkinsfile

**Problème:** Le stage "Deploy to TAF" était en dehors du bloc `pipeline`.

**Solution:**

- Déplacé le stage de déploiement à l'intérieur du bloc `stages`
- Ajout d'un titre plus clair: "Deploy to TAF" au lieu de "Deploy to TAF (A - minimal)"

### 3. Build CodeQL

**Problème:** CodeQL échouait car les compilations Java échouaient.

**Solution:**

- Configuration correcte de JAVA_HOME dans le script `codeql-build-java.sh`
- Export des variables d'environnement Java avant chaque build

### 4. Dockerfile amélioré

**Ajouts:**

- Installation de Python3 et pip (utiles pour les scripts d'analyse)
- Vérification de l'installation Java avec `java -version`
- Meilleure documentation

## 📝 Changements Détaillés

### Jenkinsfile

#### Variables d'environnement ajoutées:

```groovy
environment {
  JAVA_HOME = "/opt/jdk21"
  PATH = "/opt/jdk21/bin:${env.PATH}"
  // ... autres variables existantes
}
```

#### Stage "Verify toolchain":

```bash
echo "JAVA_HOME=${JAVA_HOME}"  # Ajout pour vérification
```

#### Stage "Build (best effort)":

```bash
# Configuration Java explicite pour Gradle
(cd "$d" && ./gradlew build -x test -Dorg.gradle.java.home=/opt/jdk21)

# Configuration Java explicite pour Maven
JAVA_HOME=/opt/jdk21 ./mvnw -q -DskipTests package
```

#### Stage "CodeQL database + analyze":

```bash
# Script de build avec configuration Java
cat > codeql-build-java.sh << 'EOF'
#!/bin/bash
set -eux
export JAVA_HOME=/opt/jdk21
export PATH=/opt/jdk21/bin:$PATH
# ... reste du script
EOF
```

#### Stage "Deploy to TAF":

- Déplacé de l'extérieur vers l'intérieur du bloc `stages`
- Titre simplifié

### Dockerfile

#### Améliorations:

```dockerfile
# Installation de Python (pour les scripts d'analyse)
RUN apt-get install -y python3 python3-pip

# Vérification de l'installation Java
RUN java -version && javac -version
```

## 🚀 Déploiement

### Mise à jour du Jenkins

1. **Arrêter Jenkins:**
   
   ```bash
   docker compose down
   ```

2. **Reconstruire l'image avec le nouveau Dockerfile:**
   
   ```bash
   docker compose build
   ```

3. **Redémarrer Jenkins:**
   
   ```bash
   docker compose up -d
   ```

### Mise à jour du Jenkinsfile

1. Remplacer l'ancien `Jenkinsfile` par le nouveau dans votre repository

2. Commit et push:
   
   ```bash
   git add Jenkinsfile
   git commit -m "Fix: Configure Java 21 for Gradle and Maven builds"
   git push
   ```

3. Jenkins détectera automatiquement le changement et utilisera le nouveau fichier

## ✅ Vérification

### Test de la configuration Java:

Après redémarrage de Jenkins, le stage "Verify toolchain" devrait afficher:

```
JAVA_HOME=/opt/jdk21
openjdk version "21.0.10" 2026-01-20 LTS
javac 21.0.10
```

### Build Gradle réussi:

Les builds Gradle dans `auth`, `gateway`, `registry`, et `user` devraient maintenant compiler sans erreur.

### Build Maven réussi:

Les builds Maven dans les sous-projets devraient également compiler correctement.

### CodeQL:

La création de la base de données Java et l'analyse devraient se terminer avec succès:

```
=== Creating Java database ===
=== Analyzing Java with 4096MB RAM ===
=== Java analysis complete ===
```

## 📊 Workflow CI/CD Complet

```
1. Checkout
   ↓
2. Verify toolchain (✅ vérifie Java 21)
   ↓
3. Install Node.js
   ↓
4. Download CodeQL CLI
   ↓
5. Download CodeQL Query Packs
   ↓
6. Build (best effort) (✅ utilise Java 21)
   ↓
7. CodeQL database + analyze (✅ utilise Java 21)
   ↓
8. Quality Gate CodeQL
   ↓
9. Archive SARIF
   ↓
10. Deploy to TAF (seulement sur branche main)
```

## 🐛 Troubleshooting

### Si Gradle échoue toujours:

Vérifier que `/opt/jdk21` existe dans le conteneur:

```bash
docker exec -it <jenkins-container> ls -la /opt/jdk21
```

### Si Maven échoue toujours:

Vérifier la variable JAVA_HOME dans les logs:

```bash
docker exec -it <jenkins-container> echo $JAVA_HOME
```

### Si CodeQL échoue:

1. Vérifier que les builds précédents ont réussi
2. Vérifier les logs du script `codeql-build-java.sh`
3. Augmenter la RAM si nécessaire: `CODEQL_RAM = "8192"`

## 📚 Ressources

- [Gradle Toolchain Documentation](https://docs.gradle.org/current/userguide/toolchains.html)
- [CodeQL CLI Manual](https://codeql.github.com/docs/codeql-cli/)
- [Jenkins Pipeline Syntax](https://www.jenkins.io/doc/book/pipeline/syntax/)

## 🔄 Prochaines Étapes Recommandées

1. **Tests automatisés:** Réactiver les tests (`-x test` pourrait être enlevé après résolution des problèmes)
2. **Cache Gradle/Maven:** Implémenter un cache pour accélérer les builds
3. **Notifications:** Ajouter des notifications Slack/Email en cas d'échec
4. **Optimisation CodeQL:** Ajuster les seuils de quality gate selon vos besoins
5. **Multi-branch:** Tester le pipeline sur différentes branches

## 📞 Support

Pour toute question ou problème, consulter:

- Les logs Jenkins: `http://your-jenkins-url/job/your-job/lastBuild/console`
- Les artefacts SARIF: disponibles dans chaque build
- La documentation CodeQL dans le repository

---

### Annexe D — Jenkinsfile (référence)

```groovy
pipeline {
  agent any
  options { timestamps() }
  environment {
    CODEQL_VERSION = "2.24.1"
    CODEQL_DIR = "${WORKSPACE}/codeql"
    CODEQL_RAM = "4096"
    NODE_VERSION = "20.18.1"
    NODE_DIR = "${WORKSPACE}/node"

    // Java 21 configuration
    JAVA_HOME = "/opt/jdk21"
    PATH = "/opt/jdk21/bin:${env.PATH}"

    // Quality Gate thresholds
    MAX_CRITICAL_ISSUES = "0"
    MAX_HIGH_ISSUES = "5"
    MAX_MEDIUM_ISSUES = "20"
  }
  stages {
    stage('Checkout') {
      steps { checkout scm }
    }
    stage('Verify toolchain') {
      steps {
        sh '''
          set -eux
          whoami
          id
          echo "JAVA_HOME=${JAVA_HOME}"
          java -version
          javac -version
          git --version
          curl --version
          unzip -v | head -n 1
          node --version || true
          npm --version || true
        '''
      }
    }
    stage('Install Node.js') {
      steps {
        sh '''
          set -eux
          if [ -x "${NODE_DIR}/bin/node" ]; then
            echo "Node.js is already installed in workspace: $(${NODE_DIR}/bin/node --version)"
          else
            echo "Installing Node.js ${NODE_VERSION}..."
            rm -f node.tar.gz
            curl -fL --retry 5 --retry-delay 2 \
              -o node.tar.gz \
              "https://nodejs.org/dist/v${NODE_VERSION}/node-v${NODE_VERSION}-linux-x64.tar.gz"
            ls -lh node.tar.gz
            rm -rf "${NODE_DIR}"
            mkdir -p "${NODE_DIR}"
            tar -xzf node.tar.gz -C "${NODE_DIR}" --strip-components=1
            rm -f node.tar.gz
          fi
          export PATH="${NODE_DIR}/bin:$PATH"
          echo "Node.js version: $(node --version)"
          echo "npm version: $(npm --version)"
        '''
      }
    }
    stage('Download CodeQL CLI') {
      steps {
        sh '''
          set -eux
          rm -f codeql.zip
          curl -fL --retry 5 --retry-delay 2 \
            -o codeql.zip \
            "https://github.com/github/codeql-cli-binaries/releases/download/v${CODEQL_VERSION}/codeql-linux64.zip"
          ls -lh codeql.zip
          head -c 200 codeql.zip || true
          rm -rf "${CODEQL_DIR}"
          unzip -q codeql.zip -d "${WORKSPACE}"
          "${CODEQL_DIR}/codeql" version
        '''
      }
    }
    stage('Download CodeQL Query Packs') {
      steps {
        sh '''
          set -eux
          "${CODEQL_DIR}/codeql" pack download codeql/java-queries
          "${CODEQL_DIR}/codeql" pack download codeql/javascript-queries
          "${CODEQL_DIR}/codeql" resolve packs
          "${CODEQL_DIR}/codeql" resolve languages
        '''
      }
    }
    stage('Build (best effort)') {
      steps {
        sh '''
          set -eux
          export JAVA_HOME=/opt/jdk21
          export PATH=/opt/jdk21/bin:$PATH

          for d in auth gateway registry user; do
            if [ -x "$d/gradlew" ]; then
              echo "== Gradle build in $d =="
              (cd "$d" && ./gradlew build -x test -Dorg.gradle.java.home=/opt/jdk21) || echo "WARN: Gradle build failed in $d (continuing)"
            fi
          done

          for w in $(find . -maxdepth 4 -name mvnw -type f); do
            d=$(dirname "$w")
            echo "== Maven build in $d =="
            (cd "$d" && chmod +x mvnw && JAVA_HOME=/opt/jdk21 ./mvnw -q -DskipTests package) || echo "WARN: Maven build failed in $d (continuing)"
          done
        '''
      }
    }
    stage('CodeQL database + analyze (Java + JS)') {
      steps {
        sh '''
          set -eux
          export PATH="${NODE_DIR}/bin:$PATH"
          export JAVA_HOME=/opt/jdk21
          export PATH=/opt/jdk21/bin:$PATH
          rm -rf codeql-db-java codeql-db-js codeql-*.sarif

          cat > codeql-build-java.sh << 'EOF'
#!/bin/bash
set -eux
export JAVA_HOME=/opt/jdk21
export PATH=/opt/jdk21/bin:$PATH

for dir in auth gateway registry user; do
  if [ -x "${dir}/gradlew" ]; then
    echo "== CodeQL trace Gradle in ${dir} =="
    (cd "${dir}" && ./gradlew --no-daemon clean compileJava -Dorg.gradle.java.home=/opt/jdk21)
  fi
done
EOF
          chmod +x codeql-build-java.sh

          echo "=== Creating Java database ==="
          "${CODEQL_DIR}/codeql" database create codeql-db-java \
            --language=java \
            --source-root . \
            --command=./codeql-build-java.sh

          echo "=== Analyzing Java with ${CODEQL_RAM}MB RAM ==="
          "${CODEQL_DIR}/codeql" database analyze codeql-db-java \
            codeql/java-queries:codeql-suites/java-security-and-quality.qls \
            --format=sarifv2.1.0 \
            --output=codeql-java.sarif \
            --ram=${CODEQL_RAM} \
            --threads=0

          echo "=== Java analysis complete ==="
          ls -lh codeql-java.sarif

          echo "=== Creating JavaScript/TypeScript database ==="
          "${CODEQL_DIR}/codeql" database create codeql-db-js \
            --language=javascript \
            --source-root .

          echo "=== Analyzing JavaScript/TypeScript with ${CODEQL_RAM}MB RAM ==="
          "${CODEQL_DIR}/codeql" database analyze codeql-db-js \
            codeql/javascript-queries:codeql-suites/javascript-security-and-quality.qls \
            --format=sarifv2.1.0 \
            --output=codeql-js.sarif \
            --ram=${CODEQL_RAM} \
            --threads=0

          echo "=== JavaScript/TypeScript analysis complete ==="
          ls -lh codeql-js.sarif

          echo "=== All analyses complete ==="
          ls -lh codeql-*.sarif
        '''
      }
    }
    stage('Quality Gate CodeQL') {
      steps {
        script {
          sh '''
            set -eux

            cat > analyze_sarif.py << 'PYTHON_EOF'
#!/usr/bin/env python3
import json
import sys
import os

def analyze_sarif_file(filepath):
    with open(filepath, 'r') as f:
        data = json.load(f)

    severity_counts = {
        'critical': 0,
        'high': 0,
        'medium': 0,
        'low': 0,
        'note': 0,
        'unknown': 0
    }

    for run in data.get('runs', []):
        for result in run.get('results', []):
            level = result.get('level', 'note').lower()

            if level == 'error':
                tags = []
                for rule in run.get('tool', {}).get('driver', {}).get('rules', []):
                    if rule.get('id') == result.get('ruleId'):
                        tags = rule.get('properties', {}).get('tags', [])
                        break

                if 'security' in tags and any(t in tags for t in ['external/cwe/cwe-89', 'external/cwe/cwe-79', 'external/cwe/cwe-78']):
                    severity_counts['critical'] += 1
                else:
                    severity_counts['high'] += 1
            elif level == 'warning':
                severity_counts['medium'] += 1
            elif level == 'note':
                severity_counts['low'] += 1
            else:
                severity_counts['unknown'] += 1

    return severity_counts

def main():
    max_critical = int(os.environ.get('MAX_CRITICAL_ISSUES', '0'))
    max_high = int(os.environ.get('MAX_HIGH_ISSUES', '5'))
    max_medium = int(os.environ.get('MAX_MEDIUM_ISSUES', '20'))

    total_counts = {
        'critical': 0,
        'high': 0,
        'medium': 0,
        'low': 0,
        'note': 0,
        'unknown': 0
    }

    sarif_files = ['codeql-java.sarif', 'codeql-js.sarif']

    for sarif_file in sarif_files:
        if os.path.exists(sarif_file):
            print(f"\\n=== Analyzing {sarif_file} ===")
            counts = analyze_sarif_file(sarif_file)

            for severity, count in counts.items():
                total_counts[severity] += count
                if count > 0:
                    print(f"  {severity.upper()}: {count}")
        else:
            print(f"WARNING: {sarif_file} not found")

    print("\\n" + "="*60)
    print("CODEQL SECURITY ANALYSIS SUMMARY")
    print("="*60)
    print(f"  CRITICAL: {total_counts['critical']}")
    print(f"  HIGH:     {total_counts['high']}")
    print(f"  MEDIUM:   {total_counts['medium']}")
    print(f"  LOW:      {total_counts['low']}")
    print(f"  TOTAL:    {sum(total_counts.values())}")
    print("="*60)

    failures = []

    if total_counts['critical'] > max_critical:
        failures.append(f"CRITICAL issues: {total_counts['critical']} (max: {max_critical})")

    if total_counts['high'] > max_high:
        failures.append(f"HIGH issues: {total_counts['high']} (max: {max_high})")

    if total_counts['medium'] > max_medium:
        failures.append(f"MEDIUM issues: {total_counts['medium']} (max: {max_medium})")

    branch_name = os.environ.get('BRANCH_NAME', '')
    is_main_branch = branch_name in ['main', 'master', 'production']

    if failures:
        print("\\n" + "!"*60)
        print("QUALITY GATE FAILED")
        print("!"*60)
        for failure in failures:
            print(f"  ✗ {failure}")
        print("!"*60)

        if is_main_branch:
            print(f"\\n⛔ Build BLOCKED on branch '{branch_name}' due to quality gate failure")
            sys.exit(1)
        else:
            print(f"\\n⚠️  Warning on branch '{branch_name}' - Quality gate would fail on main branch")
            print("Fix these issues before merging to main/master/production")
            sys.exit(0)
    else:
        print("\\n" + "✓"*60)
        print("QUALITY GATE PASSED")
        print("✓"*60)
        sys.exit(0)

if __name__ == '__main__':
    main()
PYTHON_EOF

            chmod +x analyze_sarif.py
            python3 analyze_sarif.py
          '''
        }
      }
    }
    stage('Archive SARIF') {
      steps {
        archiveArtifacts artifacts: 'codeql-*.sarif', fingerprint: true
      }
    }
    stage('Deploy to TAF') {
      when { 
        anyOf {
          branch 'main'
          branch 'demo/pr'
        }
      }
      steps {
        script {
          def TAF_HOST = '172.31.21.242'
          def TAF_USER = 'ubuntu'
          def DEPLOY_BRANCH = env.BRANCH_NAME

          sh """
            set -eux

            # Ensure .ssh directory exists with correct permissions
            mkdir -p /var/jenkins_home/.ssh
            chmod 700 /var/jenkins_home/.ssh

            # Add TAF host to known_hosts
            ssh-keyscan -H ${TAF_HOST} >> /var/jenkins_home/.ssh/known_hosts 2>/dev/null || true

            # Deploy to TAF server - checkout specific branch
            ssh ${TAF_USER}@${TAF_HOST} << 'ENDSSH'
              set -eux
              cd ~/TAF-FALL-2025

              # Fetch all updates
              git fetch --all

              # Checkout and pull the specific branch being deployed
              git checkout ${DEPLOY_BRANCH} 2>/dev/null || git chec
```

> Note: Jenkinsfile tronqué si trop long; conserver la version du dépôt comme source d’autorité.

---

### Annexe E — docker-compose-local-test.yml (référence)

```yaml
networks:
  taf-local:
    driver: bridge

volumes:
  mongodb-data:
  mysql-data:

services:
  # ============================================
  # DATABASE LAYER
  # ============================================

  mongodb:
    image: mongo:latest
    container_name: taf-mongodb
    restart: unless-stopped
    ports:
      - "27017:27017"
    environment:
      MONGO_INITDB_ROOT_USERNAME: admin
      MONGO_INITDB_ROOT_PASSWORD: admin123
      MONGO_INITDB_DATABASE: taf
    volumes:
      - mongodb-data:/data/db
    networks:
      - taf-local
    healthcheck:
      test: echo 'db.runCommand("ping").ok' | mongosh localhost:27017/test --quiet
      interval: 10s
      timeout: 5s
      retries: 5

  mysql:
    image: mysql:8.0
    container_name: taf-mysql
    restart: unless-stopped
    ports:
      - "3306:3306"
    environment:
      MYSQL_ROOT_PASSWORD: root123
      MYSQL_DATABASE: taf
      MYSQL_USER: taf
      MYSQL_PASSWORD: taf123
    volumes:
      - mysql-data:/var/lib/mysql
    networks:
      - taf-local
    healthcheck:
      test: ["CMD", "mysqladmin", "ping", "-h", "localhost"]
      interval: 10s
      timeout: 5s
      retries: 5

  # ============================================
  # SERVICE REGISTRY (EUREKA)
  # ============================================

  registry:
    build:
      context: ./registry
      dockerfile: Dockerfile.local
    container_name: taf-registry
    restart: unless-stopped
    ports:
      - "8761:8761"
    environment:
      EUREKA_USERNAME: eureka
      EUREKA_PASSWORD: eureka
      EUREKA_PORT: 8761
    networks:
      - taf-local
    healthcheck:
      test: ["CMD", "curl", "-f", "-u", "eureka:eureka", "http://localhost:8761/actuator/health"]
      interval: 30s
      timeout: 10s
      retries: 5
      start_period: 60s

  # ============================================
  # API GATEWAY
  # ============================================

  gateway:
    build:
      context: ./gateway
      dockerfile: Dockerfile
    container_name: taf-gateway
    restart: unless-stopped
    ports:
      - "8080:8080"
    environment:
      PORT_GATEWAY: 8080
      EUREKA_HOST: taf-registry
      EUREKA_PORT: 8761
      EUREKA_USERNAME: eureka
      EUREKA_PASSWORD: eureka
      ALLOWED_PATTERN: "*"
      ALLOWED_HEADERS: "*"
    depends_on:
      - registry
    networks:
      - taf-local

  # ============================================
  # AUTHENTICATION SERVICE
  # ============================================

  auth:
    build:
      context: ./auth
      dockerfile: Dockerfile
    container_name: taf-auth
    restart: unless-stopped
    ports:
      - "8081:8080"
    environment:
      PORT_AUTH: 8080
      DB_URI: mongodb://admin:admin123@mongodb:27017/taf?authSource=admin
      DB_AUTH: admin
      DB_NAME: taf
      API_TEST_TOKEN: tafSecretKeyForJWTTokenGeneration2024
      API_TEST_EXP_TIME: 86400000
      EUREKA_HOST: registry
      EUREKA_PORT: 8761
      EUREKA_USERNAME: eureka
      EUREKA_PASSWORD: eureka
      LOG_ROOT: INFO
      LOG_WEB: INFO
      LOG_HIBERNATE: INFO
      LOG_FRAMEWORK: INFO
    depends_on:
      mongodb:
        condition: service_healthy
      registry:
        condition: service_healthy
    networks:
      - taf-local
    healthcheck:
      test: ["CMD-SHELL", "code=$$(curl -sS -o /dev/null -w '%{http_code}' http://localhost:8080/actuator/health || true); test \"$$code\" = \"200\" -o \"$$code\" = \"401\""]
      interval: 30s
      timeout: 10s
      retries: 3
      start_period: 60s

  # ============================================
  # USER SERVICE
  # ============================================

  user:
    build:
      context: ./user
      dockerfile: Dockerfile.local
    container_name: taf-user
    restart: unless-stopped
    ports:
      - "8082:8080"
    environment:
      PORT_USER: 8080
      DB_URI: mongodb://admin:admin123@mongodb:27017/taf?authSource=admin
      DB_AUTH: admin
      DB_NAME: taf
      API_TEST_TOKEN: tafSecretKeyForJWTTokenGeneration2024
      API_TEST_EXP_TIME: 86400000
      EUREKA_HOST: registry
      EUREKA_PORT: 8761
      EUREKA_USERNAME: eureka
      EUREKA_PASSWORD: eureka
    depends_on:
      mongodb:
        condition: service_healthy
      registry:
        condition: service_healthy
    networks:
      - taf-local
    healthcheck:
      test: ["CMD-SHELL", "code=$$(curl -sS -o /dev/null -w '%{http_code}' http://localhost:8080/actuator/health || true); test \"$$code\" = \"200\" -o \"$$code\" = \"401\""]
      interval: 30s
      timeout: 10s
      retries: 3
      start_period: 60s

  # ============================================
  # TESTING BACKEND - TEAM 1 (SELENIUM-TEST-SERVICE)
  # ============================================

  backend-team1:
    build:
      context: ./selenium-test-Service
      dockerfile: Dockerfile.local
    container_name: taf-backend-team1
    restart: unless-stopped
    ports:
      - "8083:8080"
    environment:
      SPRING_APPLICATION_NAME: team1
      SERVER_PORT: 8080
      DB_URI: mongodb://admin:admin123@mongodb:27017/taf?authSource=admin
      DB_AUTH: admin
      DB_NAME: taf
      API_TEST_TOKEN: tafSecretKeyForJWTTokenGeneration2024
      API_TEST_EXP_TIME: 86400000
      EUREKA_HOST: registry
      EUREKA_PORT: 8761
      EUREKA_USERNAME: eureka
      EUREKA_PASSWORD: eureka
      SELENIUM_URL: http://selenium-team1
      SELENIUM_PORT: 4444
      API_TEST_URL: http://testapi-team1
      API_TEST_PORT: 8080
    depends_on:
      mongodb:
        condition: service_healthy
      registry:
        condition: service_healthy
    networks:
      - taf-local
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:8080/actuator/health"]
      interval: 30s
      timeout: 10s
      retries: 3
      start_period: 90s

  # ============================================
  # TESTING BACKEND - TEAM 2 (TESTAPI-SERVICE)
  # ============================================

  backend-team2:
    build:
      context: ./testapi-Service
      dockerfile: Dockerfile.local
    container_name: taf-backend-team2
    restart: unless-stopped
    ports:
      - "8084:8080"
    environment:
      SPRING_APPLICATION_NAME: team2
      SERVER_PORT: 8080
      DB_URI: mongodb://admin:admin123@mongodb:27017/taf?authSource=admin
      DB_AUTH: admin
      DB_NAME: taf
      JWT_SECRET: tafSecretKeyForJWTTokenGeneration2024
      JWT_EXPIRES: 86400000
      EUREKA_HOST: registry
      EUREKA_PORT: 8761
      EUREKA_USERNAME: eureka
      EUREKA_PASSWORD: eureka
      SELENIUM_URL: http://selenium-team2
      SELENIUM_PORT: 4444
      TEST_API_SERVICE_URL: http://testapi-team2
      TEST_API_SERVICE_PORT: 8080
    depends_on:
      mongodb:
        condition: service_healthy
      registry:
        condition: service_healthy
    networks:
      - taf-local
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:8080/actuator/health"]
      interval: 30s
      timeout: 10s
      retries: 3
      start_period: 90s

  # ============================================
  # TESTING BACKEND - TEAM 3 (TEST-PERFORMANCE-SERVICE)
  # ============================================

  backend-team3:
    build:
      context: ./test-performance-Service
      dockerfile: Dockerfile.local
    container_name: taf-backend-team3
    restart: unless-stopped
    ports:
      - "8085:8080"
    environment:
      SPRING_APPLICATION_NAME: team3
      SERVER_PORT: 8080
      DB_URI: mongodb://admin:admin123@mongodb:27017/taf?authSource=admin
      DB_AUTH: admin
      DB_NAME: taf
      API_TEST_TOKEN: tafSecretKeyForJWTTokenGeneration2024
      API_TEST_EXP_TIME: 86400000
      EUREKA_HOST: registry
      EUREKA_PORT: 8761
      EUREKA_USERNAME: eureka
      EUREKA_PASSWORD: eureka
      SELENIUM_URL: http://selenium-team3
      SELENIUM_PORT: 4444
      API_TEST_URL: http://testapi-team3
      API_TEST_PORT: 8080
    depends_on:
      mongodb:
        condition: service_healthy
      registry:
        condition: service_healthy
    networks:
      - taf-local
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:8080/actuator/health"]
      interval: 30s
      timeout: 10s
      retries: 3
      start_period: 90s

  # ============================================
  # SELENIUM GRID - TEAM 1
  # ============================================

  selenium-team1:
    image: selenium/standalone-chrome:latest
    container_name: taf-selenium-team1
    restart: unless-stopped
    ports:
      - "4444:4444"
      - "7900:7900"  # VNC server for viewing tests
    shm_size: 2gb
    networks:
      - taf-local
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:4444/status"]
      interval: 10s
      timeout: 5s
      retries: 5

  # ============================================
  # SELENIUM GRID - TEAM 2
  # ============================================

  selenium-team2:
    image: selenium/standalone-chrome:latest
    container_name: taf-selenium-team2
    restart: unless-stopped
    ports:
      - "4445:4444"
      - "7901:7900"
    shm_size: 2gb
    networks:
      - taf-local
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:4444/status"]
      interval: 10s
      timeout: 5s
      retries: 5

  # ============================================
  # SELENIUM GRID - TEAM 3
  # ============================================

  selenium-team3:
    image: selenium/standalone-chrome:latest
    container_name: taf-selenium-team3
    restart: unless-stopped
    ports:
      - "4446:4444"
      - "7902:7900"
    shm_size: 2gb
    networks:
      - taf-local
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:4444/status"]
      interval: 10s
      timeout: 5s
      retries: 5

  # ============================================
  # FRONTEND - TEAM 1 (SELENIUM-TEST-SERVICE)
  # ============================================

  frontend-team1:
    build:
      context: ./selenium-test-Service
      dockerfile: frontend/Dockerfile
    container_name: taf-frontend-team1
    restart: unless-stopped
    ports:
      - "4200:80"
    environment:
      API_BASE_URL: http://gateway:8080
    depends_on:
      - gateway
      - backend-team1
    networks:
      - taf-local

  # ============================================
  # FRONTEND - TEAM 2 (TESTAPI-SERVICE)
  # ============================================

  frontend-team2:
    build:
      context: ./testapi-Service
      dockerfile: frontend/Dockerfile
    container_name: taf-frontend-team2
    restart: unless-stopped
    ports:
      - "4300:80"
    environment:
      API_BASE_URL: http://gateway:8080
    depends_on:
      - gateway
      - backend-team2
    networks:
      - taf-local

  # ============================================
  # FRONTEND - TEAM 3 (TEST-PERFORMANCE-SERVICE)
  # ============================================

  frontend-team3:
    build:
      context: ./test-performance-Service
      dockerfile: frontend/Dockerfile
    container_name: taf-fron
```

> Note: fichier tronqué si trop long; conserver la version du dépôt comme source d’autorité.
