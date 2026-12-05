# ESGI – Déploiement continu avec GitHub Actions

Dépôt GitHub : **https://github.com/AllanDe9/ESGI-CI-CD**

Ce dépôt contient les trois exercices GitHub Actions du support de cours « Déploiement continu ». Le projet Node.js est volontairement minimal : il ne sert qu'à faire tourner les workflows.

## Structure du projet

```
.github/workflows/
  ci-exo1.yml   # Exercice 1 – Valider un projet
  ci-exo2.yml   # Exercice 2 – Produire un artefact
  ci-exo3.yml   # Exercice 3 – Construire, tester et déployer
scripts/build.js  # Script de build : génère dist/index.js
package.json      # Scripts npm : build (node scripts/build.js) et test (node --test)
```

## Exercice 1 – Valider un projet

Fichier : [`ci-exo1.yml`](.github/workflows/ci-exo1.yml)
Déclenchement : automatique, à chaque `push`.

Étapes :
1. récupère le code (`actions/checkout`) ;
2. installe Node.js avec le cache npm (`actions/setup-node`, `cache: npm`) ;
3. installe les dépendances (`npm ci`) ;
4. lance les tests (`npm test`) ;
5. écrit le statut du job, la ref et le SHA du commit dans `$GITHUB_STEP_SUMMARY`. Cette étape tourne même si les tests échouent, grâce à `if: always()`.

## Exercice 2 – Produire un artefact

Fichier : [`ci-exo2.yml`](.github/workflows/ci-exo2.yml)
Déclenchement : manuel (`workflow_dispatch`), depuis l'onglet **Actions** puis **Run workflow**.

Étapes :
1. récupère le code, installe Node.js et les dépendances ;
2. lance le build (`npm run build`) ;
3. vérifie que `dist/index.js` existe. S'il manque, le job échoue et une annotation `::error::` apparaît dans l'interface GitHub ;
4. sauvegarde `dist/` comme artefact nommé `dist` (`actions/upload-artifact`) ;
5. écrit un résumé du build : statut, branche, commit, date, auteur du déclenchement, version de Node, nombre de fichiers et taille de `dist/`.

## Exercice 3 – Construire, tester et déployer

Fichier : [`ci-exo3.yml`](.github/workflows/ci-exo3.yml)
Déclenchement : manuel, avec le paramètre `environment` (`staging` ou `production`).

L'application est construite une seule fois. Le même build est testé sur quatre configurations, puis déployé :

```
                 ┌─ Node 20 / Ubuntu  ─┐
build → artifact ├─ Node 20 / Windows ─┤→ deploy
                 ├─ Node 22 / Ubuntu  ─┤
                 └─ Node 22 / Windows ─┘
```

| Job | Rôle |
|---|---|
| `build` | Installe les dépendances, lance `npm run build` et publie `dist/` dans l'artefact `application`. |
| `test` | Attend `build` (`needs: build`). La matrice couvre Node 20 et 22 sur Ubuntu et Windows. Au plus deux variantes tournent en même temps (`max-parallel: 2`), et un échec n'interrompt pas les autres (`fail-fast: false`). Chaque variante récupère l'artefact puis lance `npm test`. |
| `deploy` | Attend toute la matrice (`needs: test`) et utilise l'Environment choisi au déclenchement. Il récupère l'artefact, affiche `API_URL` et résume la cible, l'URL et le commit dans `$GITHUB_STEP_SUMMARY`. |

Chaque job n'a que le droit de lire le contenu du dépôt (`permissions: contents: read`), selon le principe du moindre privilège.

### Configuration côté GitHub

Les deux Environments sont créés dans **Settings → Environments** :

| Environment | Variable `API_URL` | Protection |
|---|---|---|
| `staging` | `https://api-staging.example.com` | aucune |
| `production` | `https://api.example.com` | approbation obligatoire avant le déploiement |

## Lancer le projet en local

```bash
npm ci
npm run build   # génère dist/index.js
npm test
```

## Lancer les workflows manuels avec `gh`

```bash
gh workflow run ci-exo2.yml
gh workflow run ci-exo3.yml -f environment=staging
gh workflow run ci-exo3.yml -f environment=production   # attend l'approbation
```
