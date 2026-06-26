# CD - Mise en place des tests

## CD - Run test on Github actions

### Intention

Nous avons vu comment exécuter des tests en local afin de valider le bon comportement de notre code. Il est venu le temps d'exécuter les mêmes tests, lorsque nous livrons du code sur le dépôt commun (_repository_).

### Configuration des GitHub Actions

Notre solution (code) embarque déjà les compostants nécessaires pour les tests:

* les classes de tests
* un moteur de tests

Il nous manque un environnement d'exécution (mémoire et puissanace de calcul) ainsi qu'une ressource qui exécutera la procédure de test et nous présentera les résultats.

L'idée n'est pas de remplacer nos tests locaux, mais de configurer un mécanisme similaire qui sera lancé avant d'intégrer notre code à une branche sensible, telle que _develop_ ou _main_, afin de nous protéger contre du code qui aurait "évité" nos tests locaux.

#### Prérequis

Récupérez le dépôt suivant:

{% embed url="https://github.com/CPNV-CFC-I324-DEVOPS/testing-training.git" %}

* Réalisez un _fork_
* Récupérérer le code en local _clone_
*   Résoudre les dépendances

    ```
    npm install
    ```
*   Lancer les tests

    ```
    npm run test
    ```

{% hint style="warning" %}
Vous devriez avoir tous les tests en échecs. C'est normal. Vous validez ainsi le bon fonctionnement du moteur de tests ainsi que l'exploitation de la classe de test.
{% endhint %}

#### Configurer une nouvelle actions

* Naviguer sur l'onglet Github Actions

<figure><img src="../../.gitbook/assets/image (5).png" alt=""><figcaption></figcaption></figure>



* Sélectionner l'outil CI adapté pour node.js

<figure><img src="../../.gitbook/assets/image-1.png" alt=""><figcaption></figcaption></figure>



* Une Github Actions est automatiquement créé

<figure><img src="../../.gitbook/assets/image-2.png" alt=""><figcaption></figcaption></figure>



* _Commit_ et proposer des modifications comme suit

<figure><img src="../../.gitbook/assets/image-3.png" alt=""><figcaption></figcaption></figure>



* Une pull request est automatiquement créé

<figure><img src="../../.gitbook/assets/image-4.png" alt=""><figcaption></figcaption></figure>

* Observer le résultat des tests

<figure><img src="../../.gitbook/assets/image-5.png" alt=""><figcaption></figcaption></figure>

#### Limiter les tests sur la version 22 de node

* Observer le résultat de la première séquence de test
* Modifier la configuration pour cibler les tests uniquement sur la version 22 de node

```yaml
[...]
    strategy:
      matrix:
        node-version: [22.x]
        # See supported Node.js release schedule at https://nodejs.org/en/about/releases/
[...]
```

* Relancer les tests et observer l'échec des tests

```bash
FAIL test/cartItem.test.js
  ✕ allGetters_NominalCase_Success (4 ms)
  ✕ constructor_InvalidArticleId_ThrowException (1 ms)
  ✕ constructor_InvalidQuantity_ThrowException (1 ms)
  ✕ constructor_InvalidPrice_ThrowException
  ✕ quantity_setQuantityNominalCase_Success
  ✕ quantity_setQuantityInvalidValue_ThrowException
  ✕ price_setPriceNominalCase_Success
  ✕ price_setPriceInvalidPrice_ThrowException
```

#### Activer le workflow pour la branche develop

* Modifier la configuration pour être activée également lorsque la branche _develop_ est ciblée par la mise à jour du code

```yaml
[...]
on:
  push:
    branches: [ "main", "develop" ]
  pull_request:
    branches: [ "main", "develop" ]
[...]
```

#### Valider les tests à distance

Processus à respecter pour valider le premier test

```bash
git flow feature start cartItem-gettersAndSetters
```

* Coder le minimum pour faire passer le test

```bash
feat: all getters and setters
refactor: ....                 // if needed 
git flow feature finish
git push (sur develop)
```

* Observer le résultat des tests
  * validera que le workflow est bien actif sur la branch _develop_
  * un des tests passé en succès sur les Github Actions

***

Processus à respecter pour valider la totalité des tests de la classe "cartItem"

```bash
git flow feature start cartItem
feat : cartItem (toutes les méthodes)
refactor: ....                // if needed
git flow feature finish
git push (sur develop)
```

* Observer le résultat des tests et ainsi
  * valider les tests et&#x20;
  * intégrer la _feature cartItem_ à la branche _develop_ distante

### Créer une release (git flow)

* Modifier la configuration du workflow en intégrant toutes les branches "release\*

```bash
on:
  push:
    branches: [ "main", "develop", 'release/*' ]
  pull_request:
    branches: [ "main", "develop", 'release/*' ]
```

* Tenter mettre à jour develop->release/1.0.0->main

```bash
git flow release start 1.0.0
git push (on release 1.0.0)
```

* Observer les github actions
* Réaliser des modifications (fix)

```bash
docs: update readme title (title must be accored to the repo's name)
test: fix setters and getters test ("articleId" is tested two times, instead of "name")
git push (sur release 1.0.0)
```

* Observer les github actions

### Livrer la release en production

Note : à la fin de cette étape, nous devrions avoir la release présente dans main et develop, et la branche release devrait être détruite locallement et sur le dépôt.

Avant de vous lancer, identifier sur ce schéma là où nous nous trouvons.

{% embed url="https://nvie.com/posts/a-successful-git-branching-model/" %}

* Terminer la release

```
git flow release finish 1.0.0
```

* Git va ensuite vous demander différentes opérations via l'éditeur de texte de Linux (vi, vim).

{% hint style="warning" %}
Il est important de valider les 3 étapes suivantes pour terminer une release proprement:

* un premier message va vous être demandé pour accompagné le commit sur la branch main
* un second message sera demandé pour ajouter un "tag" à votre release. Il s'agira de mentionner simplement le numéro de la version "1.0.0"
* un troisième message pour accompagner le commit sur la branche develop
{% endhint %}

* Etudiez bien la synthèse des opérations réalisées par Git flow
  * Merge into main
  * Tag release
  * Merge into develop
  * Delete local and remote branch release
* Sur votre dépôt distant, observez les résultats des tests (normalement vous devriez avoir plusieurs séquence

{% hint style="info" %}
Attention de ne pas confondre ce que nous avons fait avec une release "Github" qui a pour objectif de préparer un livrable pour les "ops".

[https://docs.github.com/en/repositories/releasing-projects-on-github/managing-releases-in-a-repository](https://docs.github.com/en/repositories/releasing-projects-on-github/managing-releases-in-a-repository)
{% endhint %}
