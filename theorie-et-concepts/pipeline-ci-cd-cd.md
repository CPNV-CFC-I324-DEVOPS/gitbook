# Pipeline CI/CD/CD

## Qu'est-ce que la CI/CD/CD

<figure><img src="../.gitbook/assets/image (1).png" alt=""><figcaption></figcaption></figure>

L’acronyme **CI/CD** regroupe deux (voire trois) grandes pratiques :

* **CI** : « Continuous Integration » (intégration continue)

> Il s’agit de permettre aux développeurs de fusionner fréquemment leurs modifications de code dans une branche « commune », puis d’automatiser la construction et les tests pour valider que ces modifications n’introduisent pas de régressions.
>
> <mark style="color:orange;">Cette étape se déroule sur leur environnement de travail local.</mark>

* **CD** : « Continuous Delivery » (livraison continue)&#x20;

> Dans la livraison continue, le code validé est automatiquement mis à disposition dans un dépôt prêt pour la mise en production.
>
> <mark style="color:orange;">Cette étape se déroule sur un dépôt commun.</mark>

* CD « Continuous Deployment » (déploiement continu).

> Dans le déploiement continu, cette étape va jusqu’au déploiement automatique en production, sans intervention manuelle.
>
> <mark style="color:orange;">Cette étape ce déroule sur l'environnement du client final.</mark>

{% hint style="warning" %}
Ensemble, CI et CD forment un _pipeline CI/CD_ qui vise à automatiser et accélérer le chemin du code du commit à la production.
{% endhint %}

## Pourquoi c'est important

La CI/CD permet de :

* réduire le nombre de bogues ou d’échecs liés aux modifications de code, et diminuer la complexité des livraisons logicielles.
* accélérer les livraisons, car lorsque l’on automatise les étapes manuelles (intégration, tests, livraison), les délais sont raccourcis, et les retours utilisateurs peuvent être pris en compte plus rapidement.
* diminuer le risque lié aux livraisons, parce que le code est « prêt pour production » à tout moment (dans le cas de la livraison continue), ou même déployé immédiatement (dans le cas du déploiement continu).



## A retenir

* CI/CD = pipeline automatisé pour passer plus vite et plus sûrement du code écrit à la production.
* Cela permet à une organisation d’être plus agile, de livrer plus fréquemment, et de réagir plus rapidement aux besoins des utilisateurs.
* Mais cela implique aussi une culture, des processus et des outils adaptés : l’automatisation seule ne suffit pas.
* Le DevOps (et le DevSecOps) est le cadre dans lequel la CI/CD trouve tout son sens.
