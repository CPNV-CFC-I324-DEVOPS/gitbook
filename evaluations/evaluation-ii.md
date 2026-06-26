---
description: Cette page décrit le contenu de l'évaluation.
---

# Evaluation II

Sources : [ICT](https://www.modulbaukasten.ch/module/324/1/fr-FR?title=Prendre-en-charge-des-processus-DevOps-avec-des-outils-logiciels\&lbv=1)

## Description

Les candidats et candidates constituent un portfolio sur la partie développement (Dev). Les parties planification (Plan), codage (Code), génération (Build) et test (Test) sont évaluées.

(traduite de l'allemand)

## Lien avec la pratique

Les informaticiens prennent en compte <mark style="color:orange;">les besoins des clients</mark> et formulent à partir de ceux-ci des <mark style="color:orange;">exigences fonctionnelles</mark> et techniques qu'ils désignent de manière claire et <mark style="color:orange;">documentent en continu</mark>. Un environnement de développement adapté est mis en place conformément aux spécifications de l'entreprise et <mark style="color:orange;">les directives de codage sont vérifiées de manière aussi automatisée que possible</mark>.&#x20;

Les modifications et les extensions de l'implémentation sont représentées de manière claire et fiable dans un <mark style="color:orange;">système de gestion de logiciels</mark> (y compris les pull requests/peer reviews, le linting, le versionnage, etc.).&#x20;

Les modifications et les extensions sont <mark style="color:orange;">vérifiées automatiquement à l'aide de cas de test répétables</mark> et clairement définis.

(traduit de l'allemand)

## Objectif opérationnels

Voici les critères d'évaluations:

* [Consigner et administrer de manière compréhensible et transparente les exigences et les étapes de mise en œuvre pour le développement en équipe. \[g1.5\]](https://www.modulbaukasten.ch/module/324/1/fr-FR?title=Prendre-en-charge-des-processus-DevOps-avec-des-outils-logiciels#324.1)
* [Configurer et utiliser l’environnement de développement local de manière intégrée avec les outils d’automatisation. \[g5.1, g6.4, g6.6, h2.1, h3.2\]](https://www.modulbaukasten.ch/module/324/1/fr-FR?title=Prendre-en-charge-des-processus-DevOps-avec-des-outils-logiciels#324.2)
* [Gérer le code source et les artefacts pour un développement en équipe orienté exigences. \[g5.6, h2.4, h3.5\]](https://www.modulbaukasten.ch/module/324/1/fr-FR?title=Prendre-en-charge-des-processus-DevOps-avec-des-outils-logiciels#324.3)

## Modalités d'évaluations

L'épreuve se déroulera de la manière suivante:

### Prérequis

Les équipes auront été entraînées préalablement à l'épreuve, dans un contexte similaire. Durant l'épreuve, il s'agira de démontrer sous pression de temps que l'équipe est capable de réaliser le travail demandé, en respectant les pratiques vues en classes.

* Les équipes seront les mêmes que lors des entraînements.
* Les classes de tests sont livrées, tout comme un microservice "exemple" fonctionnel.
* Les environnements de développements ont été configurés et testés en amont.

### Déroulement

| Horaire     | Objectif                                                                                                                                                                                                                                                                                      |
| ----------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 12h45-13h30 | <p>Présentation des consignes d'épreuve.<br>---<br>Préparation des outils collaboratifs<br>- dépôt (privé, inviter l'équipe +prof en tant qu'admin)<br>- projet (ajouter la colonne "review"<br>- une discussion teams privé<br>---<br>Révision personnelle ou en équipe.<br>---<br>Pause</p> |
| 13h30-14h00 | <p>Livraison du code.<br>Les équipe analysent le travail à fournir.<br>Mise à jour du Kanban Board de l'équipe.</p>                                                                                                                                                                           |
| 14h00-16h15 | Réalisation du backlog                                                                                                                                                                                                                                                                        |
| 16h15-16h30 | Livraison                                                                                                                                                                                                                                                                                     |

### Modalités

| Critère              | Description                                                                                                                                                                                                                                                                                                                                                                                 |
| -------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Moyens auxiliaires   | Sans restriction (IA Interdites)                                                                                                                                                                                                                                                                                                                                                            |
| Forme d'examen       | Pratique                                                                                                                                                                                                                                                                                                                                                                                    |
| Forme sociale        | En équipe (au sein de l'équipe uniquement).                                                                                                                                                                                                                                                                                                                                                 |
| Compétences évaluées | <p>Chaque équipe de développement devra:</p><p></p><ul><li>Réaliser un fork <strong>PRIVE</strong> d'un dépôt existant.</li><li>Configurer un dépôt pour initier un travail collaboratif.</li><li>Exploiter un outil de gestion de projet.</li><li>Coder en partant des tests, en utilisant un VCS.</li><li>Configuration d'un Pipeline CI/CD (sans génération de release)</li></ul><p></p> |
| Pondération          | 50% du module                                                                                                                                                                                                                                                                                                                                                                               |
| Durée                | Voir [déroulement](evaluation-ii.md#deroulement)                                                                                                                                                                                                                                                                                                                                            |

### Point de départ de l'épreuve

Le code sera livré par l'enseignant, directement dans vos dépôts.

### Modalités de livraison

Au terme de l'évaluation, vous devez livrer au sein de la discussion privée avec l'enseignant:

* Un lien pointant vers votre dépôt
* Un lien pointant vers votre projet

{% hint style="warning" %}
Une fois l'épreuve terminée, dès que vous recevez la validation (via teams) de l'enseignant, vous pouvez quitter la classe et vous rendre à la cafétéria.
{% endhint %}

### Grille d'évaluation

Cette grille d'évaluation vous permet de voir l'important de chaque axe d'évaluation. Les critères plus fin découlent des pratiques git, des tests d'acceptations ainsi que des pratiques CI/CD que nous avons étudiées et pratiquées en classe.

<table><thead><tr><th width="572">Issues</th><th>Pondération</th></tr></thead><tbody><tr><td>Mise en place du pipeline et respect des bonnes pratiques</td><td>30%</td></tr><tr><td>Développement et validation des microservices</td><td>30%</td></tr><tr><td>Pratique collaboratives</td><td>30%</td></tr></tbody></table>
