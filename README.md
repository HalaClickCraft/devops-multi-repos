# TP DevOps : Déploiement et préparation des artifacts avec plusieurs dépôts GitHub

- **Module** : DevOps — 5DDSIT (2026/2027)
- **École** : EMSI Tanger
- **Encadrant** : Pr. KOUISSI Mohamed
- **Étudiante** : Hala Elhmaidi
- **Docker Hub** : `https://hub.docker.com/u/halaelhmaidi`

## Objectifs du TP

- Construire les artifacts (application Spring Boot Maven + frontend statique).
- Créer des images Docker versionnées via `Dockerfile`.
- Synchroniser les pipelines CI/CD avec **Jenkins** et publier les images sur **Docker Hub**.
- Déployer l'ensemble de manière cohérente avec **Docker Compose** (`frontend`, `backend`, `db`).

## Organisation du dépôt

```text
devops-multi-repos/
├── backend-repo/
│   ├── Dockerfile          # Build multi-stage Maven (Java 17) + runtime JRE
│   ├── Jenkinsfile         # Build Docker Image + Push vers Docker Hub
│   ├── pom.xml
│   └── src/
├── frontend-repo/
│   ├── Dockerfile          # Image nginx:alpine servant index.html
│   ├── Jenkinsfile         # Build Docker Image + Push vers Docker Hub
│   └── index.html
└── infra-deploy-repo/
    ├── docker-compose.yml  # Orchestration : frontend, backend, db (postgres:15)
    └── Jenkinsfile         # docker compose pull && docker compose up -d
```

## 1. Configuration Jenkins & Credentials

Un credential Jenkins de type **Username with password** (ID : `dockerhub-creds`) a été configuré avec le compte Docker Hub **`halaelhmaidi`** et un Personal Access Token (Read & Write).

![Jenkins Docker Hub Credentials](./docs/images/jenkins-dockerhub-creds.png)

## 2. Exécution des pipelines CI/CD (Jenkins)

Les trois jobs Pipeline pointent vers la branche `main` de ce dépôt et ont tous réussi :

1. **`backend`** (`#8` — `SUCCESS`) : build multi-stage Maven (`mvn -B clean verify`), création de l'image Docker versionnée (`main-<sha>`) et `:latest`, puis push vers Docker Hub.
2. **`frontend`** (`#4` — `SUCCESS`) : build de l'image Nginx et push vers Docker Hub (`main-<sha>` et `:latest`).
3. **`infra-deploy`** (`#2` — `SUCCESS`) : `docker compose pull` puis `docker compose up -d --remove-orphans`.

![Jenkins Pipelines Success](./docs/images/jenkins-pipelines-success.png)

## 3. Images publiées sur Docker Hub

Les deux dépôts d'images Docker sont publiés dans le namespace **`halaelhmaidi`** :

- `halaelhmaidi/frontend`
- `halaelhmaidi/backend`

![Docker Hub Repositories](./docs/images/dockerhub-repositories.png)

## 4. Accès après déploiement

| Service | Image | URL / Port |
| :--- | :--- | :--- |
| Jenkins | `myjenkins` | `http://localhost:8080` |
| Frontend | `halaelhmaidi/frontend:latest` | `http://localhost:8081` |
| Backend | `halaelhmaidi/backend:latest` | `http://localhost:8082/api/health` |
| Base de données | `postgres:15` | Port interne `5432` (volume `pgdata`) |


