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
