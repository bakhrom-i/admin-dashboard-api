# Admin Dashboard & API

> Full-stack admin dashboard with role-based auth via **Keycloak**, CRUD management, and real-time analytics — deployed on **AWS** with **Docker**.

![Build](https://img.shields.io/badge/build-passing-brightgreen) ![License](https://img.shields.io/badge/license-MIT-blue) ![Spring Boot](https://img.shields.io/badge/spring--boot-3.2-green) ![Keycloak](https://img.shields.io/badge/keycloak-24-orange) ![AWS](https://img.shields.io/badge/aws-ECS%20%7C%20RDS-yellow)

## Screenshots

> _Drop PNGs into `docs/screenshots/`._

| Login (Keycloak SSO) | Dashboard | User Management |
|---|---|---|
| ![Login](docs/screenshots/login.png) | ![Dashboard](docs/screenshots/dashboard.png) | ![Users](docs/screenshots/users.png) |

## Architecture

```mermaid
flowchart LR
    User([User])
    UI[Angular SPA<br/>nginx]
    KC[Keycloak<br/>OIDC IdP]
    API[Spring Boot API<br/>Resource Server]
    DB[(PostgreSQL)]
    WS{{WebSocket<br/>STOMP}}

    User -->|HTTPS| UI
    UI -->|Login redirect| KC
    KC -->|JWT| UI
    UI -->|Bearer JWT| API
    API -->|Validate JWT| KC
    API --> DB
    API <-->|Real-time metrics| WS
    UI <-->|Subscribe| WS
```

**AWS deployment:**

```mermaid
flowchart LR
    Internet([Internet])
    R53[Route 53]
    ALB[Application<br/>Load Balancer]
    ECS[ECS Fargate<br/>backend + frontend]
    ECR[(ECR)]
    RDS[(RDS Postgres)]
    KCC[Keycloak<br/>on Fargate]
    GHA[GitHub Actions]

    Internet --> R53 --> ALB --> ECS
    ECS --> RDS
    ECS --> KCC
    GHA -->|push image| ECR
    GHA -->|update service| ECS
    ECR --> ECS
```

## Tech Stack

- **Backend:** Spring Boot 3, Spring Security (OAuth2 Resource Server), Spring Data JPA, WebSocket/STOMP
- **Frontend:** Angular 17, keycloak-angular
- **Auth:** Keycloak 24 (realm + clients exported in `/keycloak`)
- **Database:** PostgreSQL 15
- **Infra:** Docker, docker-compose, AWS (ECS Fargate + RDS + ALB)
- **CI/CD:** GitHub Actions → ECR → ECS

## Features

- Keycloak SSO with `admin` / `manager` / `viewer` roles
- CRUD for users, organizations, audit logs
- Live dashboard widgets via WebSocket
- API docs via OpenAPI / Swagger UI at `/swagger-ui.html`
- Health & metrics via Spring Actuator + Prometheus endpoint
- Containerized for local dev and AWS ECS

## Project Structure

```
admin-dashboard-api/
├── backend/                 # Spring Boot REST API
├── frontend/                # Angular dashboard SPA
├── keycloak/                # Realm export
├── docker/                  # docker-compose, Dockerfiles
├── .github/workflows/       # CI/CD pipelines
└── docs/                    # Architecture, AWS deployment guide
```

## Local Development

```bash
cd docker
docker-compose up -d
```

| Service     | URL                       | Credentials       |
|-------------|---------------------------|-------------------|
| Frontend UI | http://localhost:4200     | (via Keycloak)    |
| Backend API | http://localhost:8080     | Bearer JWT        |
| Keycloak    | http://localhost:8081     | admin / admin     |
| Postgres    | localhost:5432            | postgres / postgres |

## Deployment notes

This project is **not deployed live** — running it requires Keycloak + Postgres + an AWS account, which doesn't help recruiters unless they want to log in. Instead, the architecture diagrams and `docker-compose.yml` show *how* it deploys; the [`.github/workflows/deploy.yml`](.github/workflows/deploy.yml) shows the actual ECR/ECS pipeline used in practice.

If you want to spin it up locally, the `docker-compose up` command above is one step.

## License

MIT
