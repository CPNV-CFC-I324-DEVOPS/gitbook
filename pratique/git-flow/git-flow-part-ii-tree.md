# Git flow - Part II - Tree

## Intention

La théorie ainsi que les questions d'analyse vous ont permis d'en savoir plus sur Git-flow. Il est venu temps de pratiquer.



## Simuler le code

Afin de ne pas experimenter "git-flow" en même temps que vous coderez, nous allons "simuler" la partie code en crééant simplement des fichiers et des répertoires afin de rester concentrer sur la pratique de GitFlow.

Exemple pour la création d'une hypothétique feature/fx qui doit contenir 3 commits (test, feat et refactor

```
//ouverture de la featureFX
git flow feature start FX

//création d'un dossier pour la feature ainsi qu'un fichier par type de commits
mkdir featureFX && cd featureFX && touch test feat refactor

//intégration des fichiers dans la branch feature 
git add test
git commit -m "test:"

git add feat
git commit -m "feat:"

git add refactor
git commit -m "refactor:"

cd ..

git flow feature finish
```

### Documentation Git-flow

{% embed url="https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow" %}

## Cahier des charges

Découvrer le Readme de ce dépôt et lancez-vous dans l'exercice.

{% hint style="warning" %}
Ce contenu est particulièrement important dans un contexte de DEVOPS. Durant les différentes évaluations du modules vous devrez être capables de démontrer votre maîtrise des commandes git-flow.
{% endhint %}

{% embed url="https://github.com/CPNV-CFC-I324-DEVOPS/git-flow-training.git" %}

## Editeur de texte Linux

Lorsque vous allez expérimenter des fermetures de feature, de hotfix ou de release, les actions réalisées par Git-Flow vont induire l'obligation de mentionner un message de commit spécifique pour le "merge".

Ce message permettra d'identifier facilement les actes de fermetures de branches.

Git va automatiquement ouvrir un éditeur de texte Linux (vi) que vous ne pourrez éviter en mentionnant "commit -m".\
Voici les commandes utiles à connaître pour "survivre" à cette étape:<br>

| Objectif                                                        | Commandes               | Résultat                                                                                                                                           |
| --------------------------------------------------------------- | ----------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------- |
| Pouvoir modifier le contenu du fichier                          | touch "i"               | L'éditeur change de mode. Vous le verrez en bas de la fenêtre.                                                                                     |
| Pouvoir enregistrer, sauvegarder et quitter l'éditeur de texte. | <p>ESC<br>":"<br>wq</p> | <p>ESC -> quitte le mode édition<br>":" permet de dialoguer avec l'éditeur<br>w -> write<br>q -> quite</p>                                         |
| Pouvoir quitter sans enregistrer.                               | <p>ESC<br>*:*<br>q!</p> | <p>ESC -> quitte le mode d'édition<br>":" -> permet de dialoguer avec l'éditeur<br>q -> quitter<br>! -> même si des modification sont en cours</p> |

### Exemples en images

L'éditeur en mode édition

<figure><img src="../../.gitbook/assets/image (2).png" alt=""><figcaption></figcaption></figure>

L'éditeur juste avant de quitter en enregistrant les modifications

<figure><img src="../../.gitbook/assets/image (4).png" alt=""><figcaption></figcaption></figure>
