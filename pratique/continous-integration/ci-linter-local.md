# CI - Linter local

## Intention

Dans ce laboratoire nous allons entraîner la mise en place d'un outil permettant de garantir la qualité du code que vous produirez.

Maintenant que vous êtes familiarisé avec l'approche BDD (Behavior Driven Development), vous comprenez l'idée de produire du code en étant concentré sur le besoin métier.

Ce que nous n'avons pas encore abordé, c'est la qualité du code. Là est l'intention de ce laboratoire.

{% hint style="warning" %}
Vous pouvez continuer de travail avec vos équipiers, mais ce laboratoire doit être réalisé par chacun des membres. Nous intégrerons ensuite ces compétences dans un projet commun.
{% endhint %}

## Configurer un Linter au sein de l'IDE

Dans l'exercice git-flow, vous avez vu des séquences de _commits_ du genre:

```
test: -> feat: -> refactor:
```

Le préfixe _refactor_ signifie que l'on ne change pas le comportement attendu du code (le besoin métier) mais que l'on améliore certains aspects, comme la syntaxe, le respect des conventions de nommages ou encore un changement de structure de code (_foreach_ vs _while_).

Ces nombreuses règles à suivre sont délicates à maintenir durant certaines phases de projets où le temps nous manque.

Et si des outils pouvaient nous aider à détecter ce type d'erreur, d'imprécisions afin de garantir un niveau de qualité identique, même sous pression de temps ?

Le manque de temps n'est pas la seule cause possible de cette perte de qualité. Lors de l'accueil d'un nouveau collaborateur, où lorsque les règles évoluent, il s'agit aussi de situations qui peuvent réduire la qualité du code.

### Tâche 001 - Configurer la bonne version (norme) du langage

#### Prérequis - récupérer le dépôt en local

* "Fork" le dépôt
* "Clone" votre dépôt en local

{% embed url="https://github.com/CPNV-CFC-I324-DEVOPS/linter-training.git" %}

Avant de pouvoir demander à notre IDE d'appliquer la bonne norme, nous devons l'informer sur cette fameuse norme. L'IDE vous proposera par défaut la version la plus à jour, mais il est possible que vous deviez modifier la version.

* Choisir la bonne version du langage au sein de l'IDE

<figure><img src="../../.gitbook/assets/webstorm-ecma.png" alt=""><figcaption></figcaption></figure>

#### Activer l'inspection du code

* Activer l'inspection

<figure><img src="../../.gitbook/assets/webstorm-inspection.png" alt=""><figcaption></figcaption></figure>



* Identifier les erreurs dans un fichier source

<figure><img src="../../.gitbook/assets/inspection-on.png" alt=""><figcaption></figcaption></figure>

* Traiter les erreurs à l'aide de la vue dédiée à l'inspection

<figure><img src="../../.gitbook/assets/inspection-view.png" alt=""><figcaption></figcaption></figure>

### Tâche 002 - Intégrer le Linter dans les dépendances de votre projet

Actuellement nous travaillons tous sur le même IDE et profitons ainsi des configurations standardisées de l'environnement.

Dans l'optique de pouvoir travailler avec des développeurs étant sur d'autres environnements, tels que Visual Studio Code, nous devons le livrer une configuration intégrée à notre projet, à nos sources.

Pour cela NPM va pouvoir nous aider.

* Profitez-en pour mettre à jour npm et node

```bash
npm install -g npm@latest
npm install -g node@latest
```

* Installer les dépendances nécessaires pour le linter

```bash
npm install --save-dev eslint
```

* Observer dans le fichier "package.json" l'ajout de la dépendance

```json
//package.json
[...]
  "devDependencies": {
    "eslint": "^9.39.1",
    "jest": "^29.7.0"
  }
[...]
```

* Configurer le linter

```
npm init @eslint/config@latest
```

```bash
@eslint/create-config: v1.11.0

√ What do you want to lint? · javascript
√ How would you like to use ESLint? · problems
√ What type of modules does your project use? · esm
√ Which framework does your project use? · none
√ Does your project use TypeScript? · No / Yes
√ Where does your code run? · node
```

* Le fichier de configuration a été initialisé et ajouté à votre projet

{% code fullWidth="true" %}
```bash
drwxr-xr-x 1 197121      0 Nov 25 10:34 ./
drwxr-xr-x 1 197121      0 Nov 25 10:31 ../
drwxr-xr-x 1 197121      0 Nov 25 10:30 .git/
-rw-r--r-- 1 197121   1716 Nov 10 18:00 .gitignore
drwxr-xr-x 1 197121      0 Nov 25 10:39 .idea/
-rw-r--r-- 1 197121    267 Nov 25 10:34 eslint.config.mjs --> config added
-rw-r--r-- 1 197121  19154 Nov 10 18:00 img.png
drwxr-xr-x 1 197121      0 Nov 25 10:34 node_modules/
-rw-r--r-- 1 197121    708 Nov 25 10:34 package.json
-rw-r--r-- 1 197121 159432 Nov 25 10:33 package-lock.json
-rw-r--r-- 1 197121   4278 Nov 10 19:39 README.md
drwxr-xr-x 1 197121      0 Nov 25 10:31 src/
```
{% endcode %}

* Ajouter une configuration pour pouvoir lancer le linter à l'aide de NPM

```bash
//package.json
[...]
    "scripts": {
    "test": "jest",
    "lint": "eslint --fix --ext .js,.jsx ." ---> config added to npm config file
  },
[...]       
```

* Lancer le script suivant dans un terminal (y compris hors de votre IDE)

```bash
npm run lint
```

{% code fullWidth="true" %}
```bash
   3:7   error  'InvalidArticleIdException' is assigned a value but never used  no-unused-vars
   4:7   error  'InvalidQuantityException' is assigned a value but never used   no-unused-vars
   5:7   error  'InvalidPriceException' is assigned a value but never used      no-unused-vars
  14:17  error  'articleId' is defined but never used                           no-unused-vars
  14:28  error  'name' is defined but never used                                no-unused-vars
  14:34  error  'quantity' is defined but never used                            no-unused-vars
  14:44  error  'price' is defined but never used                               no-unused-vars
  18:5   error  Expected to return a value in getter 'articleId'                getter-return
  22:5   error  Expected to return a value in getter 'name'                     getter-return
  26:5   error  Expected to return a value in getter 'quantity'                 getter-return
  34:5   error  Expected to return a value in getter 'price'                    getter-return
  42:5   error  Expected to return a value in getter 'total'                    getter-return
  48:9   error  '#articleId' is defined but never used                          no-unused-private-class-members
  52:9   error  '#name' is defined but never used                               no-unused-private-class-members
  56:5   error  '#validateArticleId' is defined but never used                  no-unused-private-class-members
  56:24  error  'articleId' is defined but never used                           no-unused-vars
  60:5   error  '#validateQuantity' is defined but never used                   no-unused-private-class-members
  60:23  error  'quantity' is defined but never used                            no-unused-vars
  64:5   error  '#validatePrice' is defined but never used                      no-unused-private-class-members
  64:20  error  'price' is defined but never used                               no-unused-vars

✖ 20 problems (20 errors, 0 warnings)
```
{% endcode %}

{% hint style="warning" %}
Vous obtenez le même résultat que dans l'outil d'inspection de l'IDE
{% endhint %}

### Tâche 003 - intégrer la configuration à votre VCS

* Analyser les fichiers qui ont été impacté

```bash
git status
```

```bash
On branch main
Your branch is up to date with 'origin/main'.

Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git restore <file>..." to discard changes in working directory)
        modified:   package-lock.json                                                                       
        modified:   package.json                                                                            

Untracked files:
  (use "git add <file>..." to include in what will be committed)                                                                                   
        eslint.config.mjs  
```

* Intégrer les changements

```bash
git add .
git commit -m "ci: add linter config"
```
