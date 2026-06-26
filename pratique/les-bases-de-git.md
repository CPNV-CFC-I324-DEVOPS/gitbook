# Les bases de git

## Introduction

Dans ce laboratoire nous allons installer et expérimenter les commandes de base du VCS git.

## Prérequis

* [ ] Installer git sur votre environnement

{% embed url="https://git-scm.com/install/" %}

* [ ] Installer Git-flow

| OS      | Lien                                                                                   |
| ------- | -------------------------------------------------------------------------------------- |
| Windows | Installé avec Git-SCM                                                                  |
| Mac     | [https://formulae.brew.sh/formula/git-flow](https://formulae.brew.sh/formula/git-flow) |
| Linux   | apt-get install git-flow                                                               |

## Backlog

Analysez chacune des tâches présentées ci-dessous et tenter d'y répondre.

### Tâche 001 - Initialisation de Git

{% embed url="https://git-scm.com/docs/git-init" %}

* Avec votre terminal, déplacez-vous sur votre bureau
* Créer un nouveau répertoire "Desktop/git-first-steps"
* Réaliser la commande (au sein d'un répertoire sur votre bureau)

```
git init
```

{% hint style="warning" %}
Quels impacts cela-a-t-il sur votre répertoire ?
{% endhint %}

### Tâche 002 - Vérifier l'état de votre dépôt local

{% embed url="https://git-scm.com/docs/git-status" %}

* Réaliser la commande (toujours dans le répertoire précédent)

```
git status
```

* Créer un second répertoire "Desktop/git-init-test"
* Réaliser une nouvelle fois "git status"

{% hint style="warning" %}
Quelles différences observez-vous ?
{% endhint %}

### Tâche 003 - Modifier le contenu du dépôt local

* Retourner dans le répetoire "Desktop/git-first-step"
* Ajouter les répertoires et fichiers (vides) suivants:

```
├───docs
└───src
        main.js
```

* Réalisez la commande suivante:

```
git status
```

{% hint style="warning" %}
Qu'observez-vous de particuliers ?
{% endhint %}

### Tâche 004 - Ajouter des fichiers et répertoires à suivre (track)

Git fonctionne en "trois" temps.

* Dans le premier temps, il ne suit (track) aucun fichier.
* Dès que le fichier est "staged", il est suivi pas Git.
  * Cette étape permet de préparer proprement ce que l'on va vouloir inclure dans la nouvelle version ou non.
* Dès que la version du ou des fichiers choisis et réalisés, on obtient un "commit".

***

* Ajouter des fichiers au mécanisme de suivi de Git

{% embed url="https://git-scm.com/docs/git-add" %}

```
git add ????
```

{% hint style="warning" %}
Quelle est la commande pour n'ajouter  au suivi de Git que le fichier "main.js" ?
{% endhint %}

{% hint style="warning" %}
Quelle est la commande pour ajouter la totalité des répertoires et fichiers présents dans notre dépôt local ?
{% endhint %}

### Tâche 005 - Créer une nouvelle version de votre projet

* Basé sur l'étape suivante, tenter de créer deux "commits"
  * un premier intégrant uniquement le répertoire "src" et son contenu.
  * un second intégrant le répertoire "docs" dans lequel vous aurez ajouté un document du nom de "class\_diagram.puml".

{% embed url="https://git-scm.com/docs/git-commit" %}

{% hint style="warning" %}
Quelles sont les commandes, les étapes que vous avez réalisées pour arriver à l'objectif ?
{% endhint %}

{% hint style="warning" %}
Quelle est la commande qui me permet de lister les anciennes versions de mon dépôt local ?
{% endhint %}
