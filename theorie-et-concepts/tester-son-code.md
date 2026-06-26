# Tester son code

## Introduction

Dans ce document nous allons aborder les principes de base du test dans un contexte de mise en place d'un Pipeline de type CI/CD/CD.

## Intérêt du test dans le développement

Les tests automatisés permettent de **vérifier automatiquement que le code fonctionne comme prévu**.<br>

Ils aident à :

* <mark style="color:orange;">Détecter rapidement les régressions</mark> (bugs introduits par des changements).
* <mark style="color:orange;">Améliorer la qualité logicielle</mark> en assurant la fiabilité du produit.
* Faciliter la maintenance : on peut <mark style="color:orange;">refactoriser sans crainte</mark>.
* <mark style="color:orange;">Documenter</mark> le comportement attendu du code (le test explique souvent l’intention).

### Quel est le rôle du test dans un environnement DevOps

Dans une approche DevOps et un pipeline CI/CD/CD (Continuous Integration / Continuous Delivery / Continuous Deployment) :

* Les tests sont exécutés automatiquement à chaque commit ou merge request.
* Ils garantissent que le code déployé en production reste stable.
* Un pipeline CI/CD typique :
  1. L’équipe développe → commit/push le code.
  2. Le serveur CI (ex. GitHub Actions, GitLab CI, Jenkins) lance :
     * les tests unitaires (via Jest),
     * les tests d’intégration,
     * les tests end-to-end (ex. Cypress).
  3. Si tous les tests passent → déploiement automatique possible.

Ainsi, les tests sont un pilier du DevOps, permettant l’automatisation et la fiabilité continue du produit.

***

### Approche TDD vs BDD

#### TDD – _Test-Driven Development_

Principe :

1. On écrit un test qui échoue (fonctionnalité non encore implémentée).
2. On écrit le code minimal pour le faire passer.
3. On refactorise le code tout en s’assurant que les tests restent verts.

C’est le cycle **Red → Green → Refactor**.

#### BDD - Behavior Driven Development

Le BDD va plus loin : il se concentre sur le comportement attendu du logiciel du point de vue de l’utilisateur ou du métier.\
Le vocabulaire est plus expressif et orienté métier :

* `describe` → décrit une fonctionnalité
* `it` → décrit un comportement attendu

Cela facilite la communication entre développeurs, testeurs et métier.

Intérêt du BDD :

* Tests lisibles par des non-techniciens.
* Permet de lier les spécifications aux tests.
* Renforce la collaboration dans les équipes Agile/DevOps.

***

#### Pratique de base avec Jest

Installation

```javascript
npm install --save-dev jest
```

Package.json

```javascript
"scripts": {
  "test": "jest"
}
```

Structure typique d'un projet

```javascript
src/
  addition.js
tests/
  addition.test.js
```

Test unitaire simple

```javascript
// sum.test.js
const sum = (a, b) => a + b;

test('additionne 1 + 2 = 3', () => {
  expect(sum(1, 2)).toBe(3);
});
```

## En bref

| Approche  | Objectif                          | Exemple                      | Intérêt                                 |
| --------- | --------------------------------- | ---------------------------- | --------------------------------------- |
| **TDD**   | Coder guidé par les tests         | Red → Green → Refactor       | Code fiable et maintenable              |
| **BDD**   | Tester le comportement attendu    | `describe` / `it` lisibles   | Communication claire et orientée métier |
| **CI/CD** | Automatiser la validation du code | Tests intégrés dans pipeline | Qualité continue et livraison rapide    |

\
<br>
