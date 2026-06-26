# CD - Continuous  Delivery

## Introduction

La **Continuous Delivery** (livraison continue) est une pratique qui vise à rendre le code **toujours prêt à être déployé**.

{% hint style="warning" %}
L’objectif : _chaque modification validée sur le projet peut être déployée en production de manière fiable et rapide_.
{% endhint %}

En d'autres termes :

> **La CI (**&#x43;ontinuous **Integration) vérifie.**\
> **La CD (**&#x43;ontinuous **Delivery) prépare et garantit la livraison.**

## Ce qu'offre la Continuous Delivery

**Un code testé et validé automatiquement**

* Chaque push doit déclencher des tests.
* On s'assure que rien ne casse après une modification.

**Un artefact ou un build prêt à être livré**

Par exemple :

* un Docker image prête à être poussée ;
* un bundle (front) compilé ;
* un package versionné.

{% hint style="warning" %}
Nous traiterons des aspects de déploiement automatique (Continous Deployment) dans un autre document
{% endhint %}

## Implication de GitHub et GitHub Actions dans la CD

### Le moteur d'automatisation - GithHub Actions

| **Linter**                                      | Assure une qualité de code homogène, détecte les erreurs de style et les mauvaises pratiques avant même l’exécution.                  |
| ----------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------- |
| **Tests automatisés**                           | Vérifient que le code fonctionne comme prévu et évitent les régressions lorsqu’on ajoute de nouvelles features.                       |
| **CI (Continuous Integration)**                 | Automatise les tests et vérifications à chaque push ; garantit que la branche reste toujours stable.                                  |
| **CD (Continuous Delivery)**                    | Prépare des versions du code toujours déployables et automatise le déploiement vers des environnements comme _staging_.               |
| **GitHub Actions**                              | Permet de créer des workflows automatisés (tests, build, déploiement, lint…) déclenchés par les actions Git.                          |
| **Environnements GitHub (staging, production)** | Séparent les secrets et configurations ; permettent des règles d’approbation et un contrôle fin du déploiement.                       |
| **Secrets GitHub**                              | Stockent de manière sécurisée les tokens, mots de passe et clés nécessaires pour déployer ou accéder à des services.                  |
| **Branch Protection Rules**                     | Empêchent les modifications directes sur des branches critiques (develop, main) ; imposent tests, reviews et PRs.                     |
| **Pull Requests (PR)**                          | Permettent de proposer une modification, d’obtenir une review, de lancer automatiquement la CI et de garantir la qualité avant merge. |
| **Code Review**                                 | Assure une validation humaine, améliore la qualité du code, favorise l’apprentissage et évite les erreurs avant intégration.          |
| **Build / Artefacts**                           | Génèrent automatiquement une version prête à être livrée (bundle, image Docker, archive…).                                            |
| **Déploiement automatique en staging**          | Permet de tester la feature comme en production, sans intervention manuelle.                                                          |
| **Déploiement manuel en production**            | Permet un contrôle final avant mise en production, réduisant les risques d’erreur.                                                    |
