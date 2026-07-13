# Architecture Notes

## Runtime Flow

1. The user logs in through `/login`.
2. `AuthController` calls `HanuScraperService.loginAndGetToken(...)`.
3. The returned portal access token is stored in the HTTP session.
4. The dashboard can synchronize course groups from the Hanoi University portal into the local H2 database.
5. The user selects courses and submits a batch registration request.
6. `RegistrationService` calls the live Hanoi University registration endpoint for each selected course and stores successful registrations locally.

## Main Components

- `controller`: MVC endpoints for authentication and dashboard actions.
- `service`: portal communication and registration orchestration.
- `model`: JPA entities for synchronized courses and local registration records.
- `repository`: Spring Data persistence layer.
- `templates`: Thymeleaf pages rendered by the Spring MVC application.

## Data Boundaries

- Hanoi University portal is the source of truth for authentication and registration submission.
- The local database is a cache plus a lightweight user activity record.
- The `Automatic Registration Course Website FE` folder is documentation and mockup material, not a deployed frontend.
