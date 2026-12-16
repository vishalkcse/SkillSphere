# SkillSphere

SkillSphere is an enterprise learning and workforce skills platform. It brings employee skill profiles, assessments, certifications, learning progress, and career planning into one Angular application backed by Spring Boot services.

> **Project status:** This repository contains a local-development setup. The included Docker Compose file starts infrastructure only; the application services are run separately. Review the security and deployment notes below before exposing the app publicly.

## What it does

- **Skills and employees:** employee profiles, skill catalog, proficiency tracking, and competency-gap views.
- **Assessments:** assessment workflows, with HR-role checks on assessment and verification endpoints.
- **Certifications:** certification records, expiry and renewal tracking, compliance views, and audit/report endpoints.
- **Learning:** courses, course content, learning paths, enrollment, progress, and completion certificates.
- **Career:** career plans, job listings, and analytics.
- **Identity:** Keycloak login and role-aware UI navigation; the skill service also synchronizes Keycloak users into its employee records.

## Architecture

```mermaid
flowchart LR
    Browser["Employee / HR / Admin browser"]
    UI["Angular 21 UI<br/>localhost:4200"]
    KC["Keycloak 24<br/>skillsphere realm<br/>localhost:8081"]
    GW["Spring Cloud API Gateway<br/>localhost:8090"]
    SK["Skill service<br/>localhost:8080"]
    LE["Learning service<br/>localhost:8082"]
    CA["Career service<br/>localhost:8083"]
    PG[("PostgreSQL 16<br/>application + Keycloak databases")]
    RD[("Redis 7")]
    KF[["Kafka + Zookeeper"]]

    Browser --> UI
    UI <-->|"OIDC login / access token"| KC
    UI -->|"HTTP + bearer token"| GW
    GW -->|"skills, employees, certifications"| SK
    GW -->|"/api/learning/**"| LE
    GW -->|"/api/career/**"| CA
    SK -->|"JPA"| PG
    LE -->|"JPA"| PG
    CA -->|"JPA"| PG
    KC -->|"realm persistence"| PG
    SK -->|"profile cache"| RD
    SK -->|"certification-renewal events"| KF
    SK -->|"client-credentials token, then user sync"| KC
```

### Main components

| Component | Responsibility |
| --- | --- |
| `frontend/skillsphere-ui` | Angular single-page application. Uses Keycloak JS for sign-in and sends bearer tokens to the gateway. |
| `backend/api-gateway` | Spring Cloud Gateway on port `8090`; routes skill, learning, and career API paths to their services. |
| `backend/skill-service` | Employee, skills, assessment, certification, competency, audit, and renewal APIs. Uses PostgreSQL, Redis caching, and Kafka renewal events. |
| `backend/learning-service` | Course, learning path, enrollment, progress, and learning-certificate APIs. |
| `backend/career-service` | Career plans, jobs, and analytics APIs. |
| Keycloak | OIDC identity provider. Holds users and realm roles and issues tokens consumed by the UI and backend. |
| PostgreSQL / Redis / Kafka | Persistence, skill-profile cache, and the certification-renewal event channel. |

The Compose stack in `infra/docker-compose.yml` runs PostgreSQL, Redis, Kafka, Zookeeper, and Keycloak. It does **not** build or start the Angular app, gateway, or Spring services.

## Why Keycloak is configured

Keycloak is the central identity provider; it avoids implementing password storage and login flows in the Angular app or each API:

1. The Angular app redirects users to the `skillsphere` realm to sign in through the `skillsphere-ui` client.
2. Keycloak issues an access token. The frontend attaches it to API requests, and the gateway is configured as an OAuth2 JWT resource server using the realm issuer.
3. Realm roles such as `EMPLOYEE`, `HR`, `TRAINING_MANAGER`, and `ADMIN` are used by the UI's role-aware routes. The skill service also converts token realm roles to Spring authorities; HR checks are present on assessment actions.
4. Separately, the skill service uses the confidential `employee-sync` client with the OAuth2 client-credentials flow to call Keycloak's Admin API and synchronize user names and attributes (such as department and role) into its employee table. This is why that client needs a secret; the browser client must not have one.

The secret was rotated because the old `employee-sync` credential had been placed in a local Java helper. A client secret grants server-side access and must not be embedded in source, committed, or included in a public frontend. The helper is excluded from Git. The replacement secret belongs only in the skill service's ignored local `.env` or a deployment secret store.

### Keycloak clients to configure

This repository does not include an exported Keycloak realm configuration, so the clients and roles must exist in the Keycloak realm:

- **`skillsphere-ui`:** public browser client; enable the standard authorization-code flow with PKCE. For local work, allow the UI origin `http://localhost:4200` and redirect URI `http://localhost:4200/*`. Do not add a client secret to Angular.
- **`employee-sync`:** confidential client with client authentication and its service account enabled. Grant only the realm-management permissions required to list/read users (typically `query-users` and `view-users`). Generate its secret in Keycloak and supply it to the skill service as `KEYCLOAK_ADMIN_CLIENT_SECRET`.
- Create and assign the realm roles used by the app. A role guard in Angular only affects navigation; it is not a substitute for API authorization.

## Technology

- **Frontend:** Angular 21, TypeScript, Angular Material, RxJS, Keycloak JS
- **Backend:** Java 21, Spring Boot 3.3, Spring Cloud Gateway, Spring Data JPA, Spring Security OAuth2 Resource Server
- **Infrastructure:** PostgreSQL 16, Redis 7, Apache Kafka, Zookeeper, Keycloak 24, Docker Compose

## Run locally

### Prerequisites

- Git
- Docker Desktop with Docker Compose
- Java 21
- Node.js and npm compatible with Angular 21

### 1. Configure and start infrastructure

From the repository root, copy the example and replace the placeholder values with local-only credentials:

```powershell
Copy-Item infra\.env.example infra\.env
Set-Location infra
docker compose up -d
```

The Compose file reads `infra\.env` for PostgreSQL and Keycloak settings. It creates a separate `keycloak` database through `init-keycloak-db.sql`; application services use the `skillsphere_db` database.

Open Keycloak at `http://localhost:8081`, sign in with the local admin values from `infra\.env`, create/select the `skillsphere` realm, then configure the two clients and roles described above. For a fresh database, the realm and clients are not automatically imported.

### 2. Configure and start backend services

Configure each service's required datasource, Keycloak issuer, and infrastructure settings using its `.env.example` as a reference. Spring Boot does not automatically load every service's `.env`; provide variables through the IDE run configuration or the process environment. The skill service explicitly imports an optional `.env` from its working directory.

For the skill service, set the local-only `backend\skill-service\.env` values, including:

```dotenv
KEYCLOAK_URL=http://localhost:8081
KEYCLOAK_REALM=skillsphere
KEYCLOAK_ADMIN_CLIENT_ID=employee-sync
KEYCLOAK_ADMIN_CLIENT_SECRET=<generated employee-sync secret>
```

Never put a real secret in `.env.example`, source files, Angular environment files, or Git. Local `.env` files are ignored by Git.

Open a new terminal at the repository root for each service, and start each in its own terminal:

```powershell
Set-Location backend\skill-service
.\mvnw.cmd spring-boot:run
```

```powershell
Set-Location backend\learning-service
.\mvnw.cmd spring-boot:run
```

```powershell
Set-Location backend\career-service
.\mvnw.cmd spring-boot:run
```

```powershell
Set-Location backend\api-gateway
.\mvnw.cmd spring-boot:run
```

Start dependencies before the services. The local service ports are `8080`, `8082`, `8083`, and `8090` respectively. The gateway's route targets and CORS origin are currently configured for local development.

### 3. Configure and start the frontend

Open a new terminal at the repository root. Check `frontend/skillsphere-ui/src/environments/environment.ts` and set the local API URL (`http://localhost:8090`) and Keycloak URL, realm, and browser client ID to match the Keycloak setup. Then:

```powershell
Set-Location frontend\skillsphere-ui
npm ci
npm start
```

Open `http://localhost:4200`. The app uses `login-required`, so a valid Keycloak user is needed to enter it.

## Tests and builds

Run backend tests from each service folder:

```powershell
Set-Location backend\skill-service
.\mvnw.cmd test
```

Repeat for `backend\learning-service`, `backend\career-service`, and `backend\api-gateway`. Build the frontend with:

```powershell
Set-Location frontend\skillsphere-ui
npm ci
npm run build
```

The skill-service context test connects to PostgreSQL, so start and configure the database before running it.
Skill-service tests set the forked JVM timezone to UTC so Java does not send an unsupported host alias such as `Asia/Calcutta` during PostgreSQL connection startup.

## Important security and deployment notes

- The current gateway permits `/api/**` and otherwise permits exchanges; the learning and career service security configurations also permit all requests. The Angular role guard is client-side only. **Do not expose this configuration publicly as production-secure authorization.** Enforce authentication and role/ownership checks at the gateway and each API before deployment.
- The Compose Keycloak command uses `start-dev`; it is intended for local development, not production.
- The gateway's route destinations and CORS allow-list are local URLs. Replace them with deployment-specific internal service URLs and exact trusted frontend origins before hosting.
- Use HTTPS for deployed UI and identity-provider traffic. Store database passwords, Keycloak admin credentials, and the `employee-sync` client secret in the hosting provider's secret manager.
- The current Compose setup uses one PostgreSQL server with separate application and Keycloak databases; it is a local development arrangement, not a production high-availability design.
- `infra/.env`, service `.env` files, and generated build/dependency folders must remain untracked. If a credential was exposed, rotate it at its issuing provider and update the service secret store.

## Repository layout

```text
backend/
  api-gateway/       Spring Cloud Gateway
  skill-service/     Employees, skills, assessments, certifications
  learning-service/  Courses, enrollments, progress
  career-service/    Career plans, jobs, analytics
database/            SQL seed data
frontend/
  skillsphere-ui/    Angular application
infra/               Local Docker Compose and environment examples
```

## License

See [LICENSE](LICENSE).
