# TP9 — Pipeline CI Docker avec GitHub Actions

## Objectif
Mettre en place un pipeline d'intégration continue qui construit une image
Docker d'une application Flask, exécute les tests unitaires, démarre le
conteneur et valide sa disponibilité via la route `/health`.

## Structure du projet
| Fichier | Rôle |
|---|---|
| `app.py` | API Flask — routes `/` et `/health` |
| `test_app.py` | Tests pytest des deux routes |
| `requirements.txt` | Dépendances (Flask, pytest) |
| `Dockerfile` | Image python:3.12-slim, utilisateur non-root, HEALTHCHECK |
| `.github/workflows/ci.yml` | Définition du pipeline |

## Déclencheurs du pipeline
- `push` sur `main`
- `pull_request` vers `main`
- `workflow_dispatch` (lancement manuel)

## Corrections apportées

### 1. Version de l'action de checkout
L'énoncé indiquait `actions/checkout@v6`, tag non résolvable par le runner
(erreur `Unable to resolve action`). Remplacé par `actions/checkout@v4`.

### 2. Environnement de travail
Le TP a été réalisé sous WSL2 (Ubuntu 24.04) et non depuis PowerShell : les
commandes `sudo`, `apt` et la syntaxe `&&` ne sont pas interprétées par
PowerShell. Le dépôt a été créé dans `~/` côté Linux et non sous
`/mnt/c/`, l'accès au système de fichiers Windows depuis WSL étant à la fois
plus lent et sujet à des problèmes de droits (échec de `ssh-keygen` avec
`Permission denied` dans `/mnt/c/WINDOWS/system32`).

### 3. Dépôt distant inexistant
Le premier `git push` a échoué avec `ERROR: Repository not found`. Le dépôt
distant n'avait pas encore été créé sur GitHub. L'erreur porte sur
l'existence du dépôt et non sur l'authentification, qui était déjà
fonctionnelle (la clé SSH ed25519 avait été validée par `ssh -T git@github.com`).

## Explications

### Conditions d'exécution des steps
- `if: always()` (nettoyage) — la suppression du conteneur s'exécute quoi qu'il
  arrive, y compris si une step précédente a échoué. Évite de laisser des
  ressources orphelines sur le runner.
- `if: failure()` (logs) — step exécutée uniquement si une step précédente a
  échoué. Sur un run réussi elle apparaît donc en « skipped », ce qui est le
  comportement attendu et non une erreur.
- `if: !cancelled()` (`docker ps -a`) — affiché en succès comme en échec, mais
  pas si le run est annulé manuellement.

### Boucle d'attente
Le conteneur met quelques secondes à démarrer. La boucle interroge `/health`
jusqu'à 15 fois avec 2 secondes d'intervalle avant de déclarer l'échec, ce qui
évite les faux négatifs liés au temps de démarrage de Flask.

### Sécurité de l'image
L'application tourne sous l'utilisateur `appuser` (uid 10001) et non root,
conformément aux bonnes pratiques de durcissement des conteneurs.

### Tag d'image
L'image est taguée avec `${GITHUB_SHA}`, le hash du commit. Chaque build est
ainsi identifié de façon unique et il n'y a pas de collision entre runs.

### Ordre des instructions du Dockerfile
`requirements.txt` est copié et installé avant le code applicatif : le cache
Docker de la couche `pip install` reste valide tant que les dépendances ne
changent pas, ce qui accélère les builds suivants.

### HEALTHCHECK
Le `HEALTHCHECK` de l'image interroge `/health` toutes les 10 secondes après un
délai de grâce de 5 secondes. Il permet à Docker de reporter l'état de santé du
conteneur (`healthy` / `unhealthy`) indépendamment de la vérification faite
dans le pipeline.

## Résultat
Pipeline vert en 15 secondes. Toutes les steps réussies, à l'exception de
l'affichage des logs, volontairement skippée en l'absence d'échec.
