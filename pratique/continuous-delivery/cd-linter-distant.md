# CD - Linter distant

## Intention

Nous avons vu précédemment comment mettre en place un _linter_ sur notre environnement local. Tentons d'obtenir le même résultat sur notre dépôt distant (_repository_).

* [Github - Resources - Testing applications with Github Actions](https://resources.github.com/learn/pathways/automation/essentials/application-testing-with-github-actions/)

### Configuration des Github Actions

* Source: [Get Started](https://github.com/marketplace/actions/super-linter#get-started) (les étapes ci-dessous en sont inspirées)
* Ajouter une configuration au Github Actions

<figure><img src="../../.gitbook/assets/github-actions-add-config.png" alt=""><figcaption></figcaption></figure>

* Déployer et configurer le linter

```yaml
name: Lint

on: # yamllint disable-line rule:truthy
  push: null
  pull_request: null

permissions: {}

jobs:
  build:
    name: Lint
    runs-on: ubuntu-latest

    permissions:
      contents: read
      packages: read
      # To report GitHub Actions status checks
      statuses: write

    steps:
      - name: Checkout code
        uses: actions/checkout@v5
        with:
          # super-linter needs the full git history to get the
          # list of files that changed across commits
          fetch-depth: 0
          persist-credentials: false

      - name: Super-linter
        uses: super-linter/super-linter@v8.2.1 # x-release-please-version
        env:
          # To report GitHub Actions status checks
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
```

* Publier la modification et faites un premier test sur la main

<figure><img src="../../.gitbook/assets/publish-linter (1).png" alt=""><figcaption></figcaption></figure>

* Créer une pull request

<figure><img src="../../.gitbook/assets/create-pull-request.png" alt=""><figcaption></figcaption></figure>



* Observer le résultat (erreur de configuration)

<figure><img src="../../.gitbook/assets/image.png" alt=""><figcaption></figcaption></figure>

* Adapter la section "env:" pour n'activer que les validations nécessaires à notre projet (js, md et git)

```yaml
        env:
          # To report GitHub Actions status checks
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
          # Only ESLint with git and markdown
          VALIDATE_JAVASCRIPT_ES: true
          VALIDATE_MARKDOWN: true
          VALIDATE_GIT: true
```

* Publier la mie à jour, dans la même branche que précédemment
* Le Linter est relancé automatiquement
* Observer les erreurs de js (identique à notre IDE local)

<figure><img src="../../.gitbook/assets/githubaction-error-js.png" alt=""><figcaption></figcaption></figure>

* Observer les erreurs de markdowns

<figure><img src="../../.gitbook/assets/githubaction-error-markdown.png" alt=""><figcaption></figcaption></figure>

{% hint style="warning" %}
Vous devez obtenir (pour le js) les mêmes erreurs que celles obtenues en local
{% endhint %}
