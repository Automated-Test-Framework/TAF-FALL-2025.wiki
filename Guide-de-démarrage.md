# Build de projet

## Build local en utilisant Docker

Pour faire le build du projet en local, un script d’orchestration sur **Powershell** permet de construire les images Docker nécessaires. Afin de lancer le script, placez vous sous la racine du projet sur **Powershell** et lancez la commande suivante:

`\start-taf-local.ps1 -Mode full -Build`

Le premier lancement du script prendra **30-45 minutes**, mais les lancements suivants ne reconstruiront que les parties ayant reçu des changements, et donc seront plus rapides.

Afin de vérifier le déploiement correct, attendez 2-3 minutes après la fin du script et lancez la commande suivante:

`docker compose -f docker-compose-local-test.yml ps`

Vous pouvez aussi vérifier les frontends à travers un navigateur internet:

- http://localhost:4200 ← Team 1 UI 
- http://localhost:4300 ← Team 2 UI
- http://localhost:4400 ← Team 3 UI
