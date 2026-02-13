## Architecture base de données MongoDB non-relationnelle (Ici pas de SQL, pas de relation, ça duplique les data)

On a essayé au maximum de réduire les relations faites par l'équipe précédente, en privilégiant les imbrications. Cependant, cela oblige à faire des [duplications](https://www.mongodb.com/docs/manual/data-modeling/handle-duplicate-data/) de données. Ça peut sembler inhabituel, mais c'est plutôt la bonne pratique en MongoDB. New mindset, le but c'est plus de penser les requêtes en mode "comment elles vont être utilisées" plutôt que de focus le design comme on le ferait en SQL.

Il se pourrait que l'imbrication des test suites dans Project soit vraiment trop large avec le temps, sachant que le max pour un document dans une collection est 16MB. C'est sûrement un besoin qui devra évoluer avec le temps IMO.

<details>
<summary>Représentation graphique</summary>
<img src="https://i.postimg.cc/PfRvS5mB/diagram-(1).jpg"/>
</details>

## Validation

Un élément à partager entre les équipes serait le schéma de validation de la base de données. Mongo offre la flexibilité d'ajouter n'importe quel champ à n'importe quel moment, il faudrait alors informer toutes les équipes de cette modification. Ce que l'on peut mettre en place est un schéma de validation qui va venir vérifier le format des données lors d'un enregistrement dans la base de données. De plus, on peut observer un pattern assez courant en Mongo qui vise à mettre un [champ version](https://www.mongodb.com/docs/manual/data-modeling/design-patterns/data-versioning/), c'est vraiment un truc niche mais c'est le fun.

<details>
<summary>Schéma validation</summary>

```javascript
db.createCollection("Users", {
  validator: {
    $jsonSchema: {
      bsonType: "object",
      title: "Users",
      required: ["_id"],
      properties: {
        "_id": { bsonType: "objectId" },
        "name": { bsonType: "string" },
        "email": { bsonType: "string" },
        "password": { bsonType: "string" },
        "roles": { bsonType: "array", items: { bsonType: "object" } },
        "createdAt": { bsonType: "date" },
        "updatedAt": { bsonType: "date" },
        "lastLoginAt": { bsonType: "date" },
        "state": { 
          bsonType: "string",
          enum: ["active", "unactive", "archived"],
        },
        "version": { bsonType: "string" },
      },
    },
  },
});

db.createCollection("Projects", {
  validator: {
    $jsonSchema: {
      bsonType: "object",
      title: "Projects",
      required: ["_id"],
      properties: {
        "_id": { bsonType: "objectId" },
        "name": { bsonType: "string" },
        "description": { bsonType: "string" },
        "testType": { bsonType: "string", enum: ["unit", "integration", "e2e"] }
        "title": { bsonType: "string" },
        "createdAt": { bsonType: "date" },
        "updatedAt": { bsonType: "date" },
        "createdBy": { bsonType: "object", title: "createdBy", properties: { "userName": { bsonType: "string" }, "userId": { bsonType: "objectId" }, }, },
        "admins": { bsonType: "array", items: { bsonType: "object" } },
        "suites": { bsonType: "array", items: { bsonType: "object" } },
        "state": { 
          bsonType: "string",
          enum: ["active", "unactive", "archived"],
        },
        "version": { bsonType: "string" },
      },
    },
  },
});

db.createCollection("TestRuns", {
  validator: {
    $jsonSchema: {
      bsonType: "object",
      title: "TestRuns",
      required: ["_id"],
      properties: {
        "_id": { bsonType: "objectId" },
        "project": { bsonType: "object", title: "project", properties: { "projectId": { bsonType: "objectId" }, "projectName": { bsonType: "string" }, "testType": { bsonType: "string", enum: ["unit", "integration", "e2e"] } }, },
        "suite": { bsonType: "object", title: "suite", properties: { "suiteId": { bsonType: "objectId" }, "suiteName": { bsonType: "string" }, "suiteDescription": { bsonType: "string" }, }, },
        "executedBy": { bsonType: "object", title: "executedBy", properties: { "userId": { bsonType: "objectId" }, "userName": { bsonType: "string" }, }, },
        "startTime": { bsonType: "timestamp" },
        "endTime": { bsonType: "timestamp" },
        "duration": { bsonType: "double" },
        "status": { bsonType: "string" },
        "testCaseRuns": { bsonType: "array", items: { bsonType: "object" } },
        "summary": { bsonType: "object", title: "summary", properties: { "passed": { bsonType: "double" }, "failed": { bsonType: "double" }, "skipped": { bsonType: "double" }, "blocked": { bsonType: "double" }, "errors": { bsonType: "double" }, "passPercentage": { bsonType: "double" }, "failPercentage": { bsonType: "double" }, }, },
        "comments": { bsonType: "array", items: { bsonType: "object" } },
        "tags": { bsonType: "array", items: { bsonType: "string" } },
        "createdAt": { bsonType: "date" },
        "updatedAt": { bsonType: "date" },
        "version": { bsonType: "string" },
      },
    },
  },
});
```
</details>

## Index

Pour améliorer les performances de la base de données, nous avons imaginé les requêtes les plus fréquentes. Nous utilisons notamment des [compound indexes](https://www.mongodb.com/docs/manual/core/indexes/index-types/index-compound/) pour optimiser les requêtes complexes combinant plusieurs critères.

### Exemples d'index créés :
- Index unique sur l'email des utilisateurs
- Index composé sur `projectId` + `startTime` pour les TestRuns
- Index sur les tags pour faciliter les recherches

<details>
<summary>Exemples</summary>

```javascript
db.Users.createIndex(
  { "email": 1 }, 
  { name: "idx_users_email_unique" }
);

db.Users.createIndex(
  { "roles.name": 1 }, 
  { name: "idx_users_roles_name" }
);

db.Users.createIndex(
  { "roles.projectId": 1 }, 
  { name: "idx_users_roles_projectId" }
);

db.Users.createIndex(
  { "state": 1 }, 
  { name: "idx_users_state" }
);

db.Users.createIndex(
  { "state": 1, "lastLoginAt": -1 }, 
  { name: "idx_users_state_lastLogin" }
);

db.Projects.createIndex(
  { "name": 1 }, 
  { name: "idx_projects_name" }
);

db.Projects.createIndex(
  { "testType": 1 }, 
  { name: "idx_projects_testType" }
);

db.Projects.createIndex(
  { "createdBy.userId": 1 }, 
  { name: "idx_projects_createdBy_userId" }
);

db.Projects.createIndex(
  { "admins.userId": 1 }, 
  { name: "idx_projects_admins_userId" }
);

db.Projects.createIndex(
  { "createdAt": -1 }, 
  { name: "idx_projects_createdAt_desc" }
);

db.Projects.createIndex(
  { "state": 1 }, 
  { name: "idx_projects_state" }
);

db.Projects.createIndex(
  { "state": 1, "createdAt": -1 }, 
  { name: "idx_projects_state_createdAt" }
);

db.Projects.createIndex(
  { "suites._id": 1 }, 
  { name: "idx_projects_suites_id" }
);

db.Projects.createIndex(
  { "suites.testCases._id": 1 }, 
  { name: "idx_projects_suites_testCases_id" }
);

db.Projects.createIndex(
  { "suites.tags": 1 }, 
  { name: "idx_projects_suites_tags" }
);

db.Projects.createIndex(
  { "name": "text", "description": "text" }, 
  { name: "idx_projects_text_search" }
);

db.TestRuns.createIndex(
  { "project.projectId": 1, "startTime": -1 }, 
  { name: "idx_testruns_projectId_startTime" }
);

db.TestRuns.createIndex(
  { "suite.suiteId": 1, "startTime": -1 }, 
  { name: "idx_testruns_suiteId_startTime" }
);

db.TestRuns.createIndex(
  { "executedBy.userId": 1, "startTime": -1 }, 
  { name: "idx_testruns_executedBy_startTime" }
);

db.TestRuns.createIndex(
  { "status": 1, "startTime": -1 }, 
  { name: "idx_testruns_status_startTime" }
);

db.TestRuns.createIndex(
  { "startTime": -1 }, 
  { name: "idx_testruns_startTime_desc" }
);

db.TestRuns.createIndex(
  { "tags": 1 }, 
  { name: "idx_testruns_tags" }
);

db.TestRuns.createIndex(
  { "testCaseRuns.testCase.testCaseId": 1 }, 
  { name: "idx_testruns_testCaseRuns_testCaseId" }
);

db.TestRuns.createIndex(
  { "project.projectId": 1, "status": 1, "startTime": -1 }, 
  { name: "idx_testruns_analytics" }
);

db.TestRuns.createIndex(
  { "createdAt": -1 }, 
  { name: "idx_testruns_createdAt_desc" }
);

db.TestRuns.createIndex(
  { "project.testType": 1, "startTime": -1 }, 
  { name: "idx_testruns_testType_startTime" }
);
```

</details>

## Agrégations

Certains champs n'ont pas besoin d'être stockés physiquement dans la base de données et peuvent être calculés dynamiquement grâce au [pipeline d'agrégation](https://www.mongodb.com/docs/manual/core/aggregation-pipeline/) de MongoDB. Cela permet de :
- Déléguer les calculs à la base de données (plus performant)
- Garantir que les données sont toujours à jour
- Réduire la taille des documents stockés
- Données toujours synchronisées  
- Réduction des risques d'incohérences  
- Aide à la réduction de la complexité du code backend ou 

<details>
<summary>Statistiques de Projet: getProjectStats</summary>

```javascript
function getProjectStats(projectId) {
  return db.Projects.aggregate([
    { $match: { _id: projectId } },
    {
      $project: {
        name: 1,
        description: 1,
        testType: 1,
        totalSuites: { $size: "$suites" },
        totalTestCases: {
          $reduce: {
            input: "$suites",
            initialValue: 0,
            in: {
              $add: ["$$value", { $size: { $ifNull: ["$$this.testCases", []] } }]
            }
          }
        }
      }
    },
  ]).toArray();
}

```
</details>

<details>
<summary>Dashboard Analytics: getDashboardAnalytics</summary>

```javascript
function getDashboardAnalytics(projectId, days = 30) {
  const startDate = new Date();
  startDate.setDate(startDate.getDate() - days);
  
  return db.TestRuns.aggregate([
    {
      $match: {
        "project.projectId": projectId,
        startTime: { $gte: startDate }
      }
    },    
    {
      $facet: {
        overview: [
          {
            $group: {
              _id: null,
              totalRuns: { $sum: 1 },
              completedRuns: {
                $sum: { $cond: [{ $eq: ["$status", "completed"] }, 1, 0] }
              },
              failedRuns: {
                $sum: { $cond: [{ $eq: ["$status", "failed"] }, 1, 0] }
              },
              averageDuration: { $avg: "$duration" }
            }
          },
          {
            $project: {
              _id: 0,
              totalRuns: 1,
              completedRuns: 1,
              failedRuns: 1,
              averageDuration: 1,
              successRate: {
                $cond: [
                  { $eq: ["$totalRuns", 0] },
                  0,
                  { $multiply: [{ $divide: ["$completedRuns", "$totalRuns"] }, 100] }
                ]
              }
            }
          }
        ],
        dailyTrend: [
          {
            $group: {
              _id: {
                $dateToString: { format: "%Y-%m-%d", date: "$startTime" }
              },
              runs: { $sum: 1 },
              passed: {
                $sum: { $cond: [{ $eq: ["$status", "completed"] }, 1, 0] }
              },
              failed: {
                $sum: { $cond: [{ $eq: ["$status", "failed"] }, 1, 0] }
              }
            }
          },
          { $sort: { _id: 1 } }
        ],
        topExecutors: [
          {
            $group: {
              _id: "$executedBy.userId",
              userName: { $first: "$executedBy.userName" },
              totalRuns: { $sum: 1 }
            }
          },
          { $sort: { totalRuns: -1 } },
          { $limit: 5 }
        ],
        recentRuns: [
          { $sort: { startTime: -1 } },
          { $limit: 10 },
          {
            $project: {
              _id: 1,
              suite: 1,
              status: 1,
              startTime: 1,
              duration: 1,
              "summary.passPercentage": 1
            }
          }
        ]
      }
    }
  ]).toArray();
}
```
</details>

<details>
<summary>Pourcentages de réussite/échec des tests: getTestRunWithPercentages</summary>

```javascript
function getTestRunWithPercentages(testRunId) {
  return db.TestRuns.aggregate([
    { $match: { _id: testRunId } },
    { $unwind: "$testCaseRuns" },
    {
      $group: {
        _id: "$_id",
        project: { $first: "$project" },
        suite: { $first: "$suite" },
        executedBy: { $first: "$executedBy" },
        startTime: { $first: "$startTime" },
        endTime: { $first: "$endTime" },
        duration: { $first: "$duration" },
        status: { $first: "$status" },
        tags: { $first: "$tags" },
        comments: { $first: "$comments" },
        testCaseRuns: { $push: "$testCaseRuns" },
        totalTestCases: { $sum: 1 },
        passed: {
          $sum: { $cond: [{ $eq: ["$testCaseRuns.status", "passed"] }, 1, 0] }
        },
        failed: {
          $sum: { $cond: [{ $eq: ["$testCaseRuns.status", "failed"] }, 1, 0] }
        },
        skipped: {
          $sum: { $cond: [{ $eq: ["$testCaseRuns.status", "skipped"] }, 1, 0] }
        },
        blocked: {
          $sum: { $cond: [{ $eq: ["$testCaseRuns.status", "blocked"] }, 1, 0] }
        },
        errors: {
          $sum: { $cond: [{ $eq: ["$testCaseRuns.status", "error"] }, 1, 0] }
        }
      }
    },
    {
      $addFields: {
        summary: {
          totalTestCases: "$totalTestCases",
          passed: "$passed",
          failed: "$failed",
          skipped: "$skipped",
          blocked: "$blocked",
          errors: "$errors",
          passPercentage: {
            $cond: [
              { $eq: ["$totalTestCases", 0] },
              0,
              {
                $multiply: [
                  { $divide: ["$passed", "$totalTestCases"] },
                  100
                ]
              }
            ]
          },
          failPercentage: {
            $cond: [
              { $eq: ["$totalTestCases", 0] },
              0,
              {
                $multiply: [
                  { $divide: ["$failed", "$totalTestCases"] },
                  100
                ]
              }
            ]
          }
        }
      }
    },
    {
      $project: {
        _id: 1,
        project: 1,
        suite: 1,
        executedBy: 1,
        startTime: 1,
        endTime: 1,
        duration: 1,
        status: 1,
        testCaseRuns: 1,
        summary: 1,
        tags: 1,
        comments: 1
      }
    }
  ]).toArray();
}

```
</details>
