# Structure des branches

<img width="412" height="151" alt="image" src="https://github.com/user-attachments/assets/8cfc6530-f41f-49ae-868f-b7bf50d99fc2" />

## Branche main

C'est la branche principale qui contient le code stable et valide pour la production.<br>
Les releases sont crées à partir de cette branche.<br>
Seules les **fusions (merges) venant de la branche DEV** sont autorisées après une validation complète

## Branche Dev

C'est une branche dédiée à l'intégration et aux tests globaux.<br>
Elle regroupe le travail de toutes les équipes.<br>
C'est l'environnement où toutes les équipes testent leurs livrables ensemble avant la mise en production.

## Branche d'équipe

Les branches d'équipes doivent être nommées comme suit: EQ_XX (ex: EQ_01)<br>
Chaque équipe dispose de sa propre branche pour intégrer, tester et valider ses fonctionnalités avant de les **fusionner dans la branche Dev**.<br>
Elles servent d'environnement intermédiaire entre les développeurs individuels et la branche Dev.

## Branche de Fonctionnalités

Elles doivent être nommées comme suit: EQ_XX-Nom_du_feature (ex: EQ_01-login)<br>
Ce sont les branches de fonctionnalités crées par les développeurs.<br>
Chaque développeur y implémente une tâche spécifique.<br>
Chaque fonctionnalité terminée et testée est fusionnée dans la branche d'équipe correspondante