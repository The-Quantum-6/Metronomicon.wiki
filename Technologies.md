# Technologies

## Version control

| Purpose | Technology |
|---|---|
| Version control system | git |
| Repository hosting | GitHub |

## Frontend

| Purpose | Technology |
|---|---|
| Frontend framework | React |
| Frontend language | TypeScript |
| Component library | Aksel |
| Styling | Tailwind |
| Static site generator | Vite |

## Backend

| Purpose | Technology |
|---|---|
| Backend language | Rust |
| Event store / Read model database | PostgreSQL |
| Object storage | Garage (S3-compatible) |
| Authentication standard | OIDC over OAuth 2.0 |

### Rust libraries (Crates)

Available on [crates.io](https://crates.io)

| Purpose | Library |
|---|---|
| Object storage connection library | aws-sdk-s3 |
| Web library | axum |
| Authentication library | openidconnect |
| Event sourcing library | cqrs-es/postgres-es |
| Database connection | sqlx |
| Serialization | serde |
| Asynchronous runtime | tokio |
| Error handling | thiserror |
| Server-side sessions | tower-sessions |
| JWT management | jsonwebtoken |

## Deployment

| Purpose | Technology |
|---|---|
| Packaging | Docker |
| Artifact hosting | Docker Hub |
| Static bundle server | NginX |
| Reverse proxy / TLS termination | Caddy |
| Automation | GitHub Actions |
| Server provisioning | NixOS anywhere |
| Secrets management | GitHub secrets/Agenix |
| Deployment system | Custom system using GitHub Actions, state stored in separate GitHub repository |