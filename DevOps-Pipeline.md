# SLIDE 1 — CONTEXTE DU PROJET

Projet : **TAF (Test Automation Framework)**  
Cours : **MGL805 – DevOps et Architecture Logicielle**

Objectif :  
Déployer une infrastructure complète sur AWS intégrant :

- Microservices Spring Boot

- Frontends Angular

- Docker & Docker Compose

- Jenkins (CI)

- CodeQL (sécurité statique)

- Déploiement automatisé

- Contrôle des coûts AWS

---

# SLIDE 2 — ARCHITECTURE GLOBALE

## Schéma simplifié

                Utilisateur
                    |
                    v
        +-------------------------+
        |     AWS EC2 (TAF)       |
        |-------------------------|
        |  Docker Engine          |
        |   |                     |
        |   +-- Gateway (8080)    |
        |   +-- Auth (8081)       |
        |   +-- User (8082)       |
        |   +-- Backend 1-3       |
        |   +-- Registry (8761)   |
        |   +-- MongoDB           |
        |   +-- MySQL             |
        |   +-- Selenium          |
        |   +-- Frontend (4200+)  |
        +-------------------------+
    
        +-------------------------+
        |    AWS EC2 (Jenkins)    |
        |-------------------------|
        |  Jenkins CI             |
        |  CodeQL                 |
        +-------------------------+

# SLIDE 3 — INFRASTRUCTURE AWS

## Services utilisés

- EC2 (Ubuntu 24.04)

- EBS GP3 (100GB)

- Security Groups

- Budget AWS

## Pourquoi 2 EC2 ?

- Séparation CI / Application

- Moins de risque de collision

- Architecture plus claire pour démonstration

---

## Illustration EC2

---

# SLIDE 4 — ARCHITECTURE DOCKER

## Orchestration

docker-compose-local-test.yml

## Avantages

- Reproductibilité

- Isolation des services

- Déploiement simple

- Healthchecks intégrés

---

## Flux Docker

`git pull docker compose down docker compose up -d --build`

Approche simple et sécuritaire.

---

# SLIDE 5 — PIPELINE CI (JENKINS)

## Étapes principales

1. Checkout GitHub

2. Validation Java 21

3. Build Gradle/Maven

4. Analyse CodeQL

5. Quality Gate

6. Build Docker

7. Déploiement via SSH

---

## Schéma CI/CD

GitHub Push
     |
     v
 Jenkins CI
     |
     +-- Build
     +-- CodeQL
     +-- Docker Build
     |
     v
 EC2 TAF (docker compose up)

## Illustration Pipeline

---

# SLIDE 6 — DEVSECOPS (CODEQL)

## Intégration sécurité

- Analyse statique Java

- Génération SARIF

- Blocage si vulnérabilités critiques

- Intégration GitHub Security

Cela permet d’éviter de déployer du code vulnérable.

---

# SLIDE 7 — INCIDENTS RÉELS RENCONTRÉS

## 1. Volume EBS saturé

Erreur :

`no space left on device`

Solution :

- Resize EBS à 100GB

- resize2fs

---

## 2. Healthcheck 401

Cause :  
Endpoint sécurisé

Correction :  
Utilisation de :

`/swagger-ui/index.html`

---

## 3. Ports bloqués

Solution :  
Configuration correcte des Security Groups

---

# SLIDE 8 — STRATÉGIE DE CONTRÔLE DES COÛTS

- AWS Budget Alert

- Une seule instance TAF

- Shutdown manuel possible

- Surveillance facturation

---

# SLIDE 9 — AMÉLIORATIONS FUTURES (RÉALISTES)

Au lieu d’architecture complexe (blue/green immédiat), approche progressive :

## 1️⃣ Déploiement plus propre

Éviter :

`git reset --hard`

Privilégier :

`git pull docker compose up -d --build`

---

## 2️⃣ Standardiser le déploiement

Créer un script :

deploy.sh

`git pull docker compose down docker compose up -d --build`

---

## 3️⃣ Sécurisation progressive

- Restreindre IP des Security Groups

- Fichier .env séparé

- Ne pas exposer tous les ports publiquement

---

## 4️⃣ Gestion des images

- Build via Jenkins

- Push vers Docker Hub privé ou ECR

- Pull côté TAF

---

# SLIDE 10 — RÉSULTAT FINAL

Le système est :

✔ Fonctionnel  
✔ Automatisé  
✔ Sécurisé (analyse statique)  
✔ Reproductible  
✔ Déployé sur AWS  
✔ Documenté

---

# Conclusion

Ce projet démontre une architecture DevOps complète, réaliste et fonctionnelle, adaptée à un contexte académique et pouvant évoluer vers une architecture plus avancée.

---
