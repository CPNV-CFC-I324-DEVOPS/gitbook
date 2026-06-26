---
description: Introduction aux systèmes de gestion de version
---

# Système de gestion de version

## Introduction

Le versioning est un système de gestion des versions, permettant de <mark style="color:orange;">suivre les modifications</mark> d’un projet au fil du temps, de <mark style="color:orange;">collaborer efficacement en équipe</mark>, et de <mark style="color:orange;">revenir à des versions antérieures</mark> si nécessaire.

## Débuts des systèmes de contrôle de version

* <mark style="color:orange;">1960s-1980s</mark> : Les premiers systèmes de contrôle de version sont apparus sur des <mark style="color:orange;">mainframes</mark> et servaient principalement pour des projets internes aux entreprises. Ils étaient souvent rudimentaires et peu adaptés à la collaboration.  <br>
* <mark style="color:orange;">SCCS</mark> (Source Code Control System, 1972) : Le SCCS, développé par Bell Labs, est considéré comme l'un des premiers systèmes de gestion de versions. Il <mark style="color:orange;">permettait de stocker les versions successives de fichiers</mark>.  <br>
* <mark style="color:orange;">RCS</mark> (Revision Control System, 1982) : L'une des premières évolutions du SCCS, RCS permettait de <mark style="color:orange;">gérer les versions de fichiers individuels</mark>, mais ne facilitait pas encore la gestion de projets complexes.

## CVS (Concurrent Versions System, 1986

* CVS est l’un des premiers systèmes à proposer un contrôle de <mark style="color:orange;">version distribué</mark>, permettant à plusieurs développeurs de travailler sur un projet en parallèle. CVS a été largement utilisé dans les <mark style="color:orange;">projets open source</mark> durant les années 1990. Cependant, il avait des limitations, notamment des conflits difficiles à gérer et une gestion centralisée des dépôts.

## Mercurial (2005)

* Mercurial est un système de contrôle de version distribué, lancé en 2005 par Matt Mackall. Conçu pour être à la fois <mark style="color:orange;">rapide et léger</mark>, il vise à faciliter la <mark style="color:orange;">gestion de projets logiciels de grande envergure</mark>.&#x20;
* Mercurial se distingue par sa simplicité d'utilisation, tout en offrant des fonctionnalités puissantes comme la <mark style="color:orange;">gestion distribuée</mark>. Il a été utilisé par des entreprises comme Mozilla.

### GIT (2005)

* <mark style="color:orange;">Git a été créé par Linus Torvalds pour le développement du noyau Linux</mark>, suite à un différend avec un autre système de contrôle de version. Git a transformé la manière dont les projets sont gérés en introduisant <mark style="color:orange;">un modèle totalement distribué</mark>.&#x20;
* Chaque développeur possède une copie complète du dépôt, ce qui permet de travailler hors ligne.&#x20;
* Git est particulièrement puissant pour la <mark style="color:orange;">gestion des branches et des fusions</mark>, et est devenu de facto le standard pour le développement logiciel open source et commercial.

### Popularisation avec GitHub (2008)

* GitHub est une plateforme de collaboration en ligne basée sur Git, lancée en 2008. Elle a grandement contribué à populariser Git, en <mark style="color:orange;">ajoutant une interface conviviale et des fonctionnalités sociales</mark> pour faciliter le partage de projets open source.&#x20;
* D'autres plateformes similaires, comme GitLab et Bitbucket, se sont également développées.

### Évolution récente et adoption massive

* Aujourd'hui, Git domine largement l'écosystème des outils de versionnement, tant pour les projets open source que pour les entreprises. D’autres systèmes comme Mercurial et SVN sont encore utilisés, mais dans une moindre mesure.
* Des outils modernes comme GitLab, Bitbucket, et Azure DevOps fournissent des intégrations continues (CI/CD), la gestion des tickets et d'autres fonctionnalités autour de Git, rendant le versionnement encore plus central dans les processus de développement.

## Conclusion

{% hint style="warning" %}
Le versioning a évolué d’un simple outil de gestion de versions à un système collaboratif central au processus de développement logiciel moderne.&#x20;
{% endhint %}

Git et Mercurial ont marqué un tournant en passant à des modèles distribués, tandis que GitHub et autres plateformes similaires ont facilité l’adoption massive du versionnement dans le monde entier.

