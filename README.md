# BidYourCar

Real-time car auction platform. [Live demo](https://bidyourcar-prod.web.app)

## Architecture

```mermaid
flowchart LR
    FE["Frontend (bidfe)"] -->|REST / WebSocket| API["Backend (bidapi)"]
    API --> PG["PostgreSQL"]
    API --> Redis["Redis"]
    API --> Storage["Cloudflare R2"]
```

## Stack

- **Backend (`bidapi`):** Kotlin, Spring Boot, PostgreSQL, Redis, Flyway, WebSocket (STOMP), Spring Security (JWT / Google OAuth2), Cloudflare R2
- **Frontend (`bidfe`):** React, TypeScript, Vite, MobX State Tree, React Router, STOMP
- **Infra:** Docker, Cloud Run, Firebase Hosting, GitHub Actions

## License

[Apache 2.0](LICENSE)
