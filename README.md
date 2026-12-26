# TP DevOps: déploiement et préparation des artifacts

Le dépôt contient les trois parties du TP dans un seul repository GitHub:

- `backend-repo/`: application Spring Boot, Dockerfile et Jenkinsfile.
- `frontend-repo/`: page web statique, Dockerfile et Jenkinsfile.
- `infra-deploy-repo/`: Docker Compose et Jenkinsfile de déploiement.

## Préparer Jenkins

1. Créer un credential Jenkins de type **Username with password**, ID `dockerhub-creds`. Mettre le username Docker Hub `HalaElhmaidi` et un Docker Hub access token comme mot de passe. Les noms d'images utilisent le namespace Docker Hub en minuscules: `halaelhmaidi`.
2. Vérifier que l'agent Jenkins a Git, Docker CLI, Docker Compose v2 et Maven (ou Java/Maven pour le backend), et qu'il peut accéder au daemon Docker.
3. Créer trois jobs Pipeline qui pointent vers ce dépôt et sa branche `main`. Utiliser ces chemins de Jenkinsfile:
   - `backend-repo/Jenkinsfile`
   - `frontend-repo/Jenkinsfile`
   - `infra-deploy-repo/Jenkinsfile`
4. Lancer le job backend et le job frontend. Ils publient des tags versionnés et mettent à jour `latest` depuis `main` ou `release`.
5. Lancer le job infra pour récupérer les images et démarrer la stack sur la machine de l'agent Jenkins.

## Accès après déploiement

- Frontend: `http://localhost:8081`
- Endpoint backend: `http://localhost:8082/api/health`

La configuration Docker Compose conserve les données PostgreSQL dans le volume `pgdata`.
