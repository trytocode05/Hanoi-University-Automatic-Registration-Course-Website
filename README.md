# Hanoi University Automatic Course Registration

Prototype web application for assisting Hanoi University students with course discovery and batch registration through the Hanoi University QLDT portal.

## Overview

This repository contains a student-built prototype that connects to the Hanoi University academic portal, retrieves available course groups, and allows a student to submit multiple registration requests from a single dashboard.

The current implementation is best understood as a working proof of concept:

- login is performed against the live Hanoi University QLDT portal
- course data can be synchronized from the portal into a local database
- selected courses can be registered in batch
- the full "automatic registration rules engine" is not implemented yet

## Project Structure

```text
Automatic-Registration-Course-Website/
  Automatic Registration Course Website BE/   Spring Boot backend and server-rendered UI
  Automatic Registration Course Website FE/   HTML and image mockups, not production runtime

docs/
  architecture.md                             High-level runtime and component notes
```

## What The Application Does

The running application currently supports:

- authenticating with Hanoi University QLDT using student credentials
- storing the returned access token in the web session
- synchronizing available course groups from the Hanoi University portal
- showing those course groups in a dashboard
- selecting multiple courses and submitting registration requests in batch
- storing a lightweight local record of successful registrations

## What It Does Not Do Yet

The current codebase does not yet provide:

- a configurable automatic registration strategy or rules engine
- robust duplicate registration protection
- timetable conflict detection
- retry and failure recovery for unstable portal responses
- a real drop-course integration with the Hanoi University portal
- production-grade security, observability, or deployment setup

## Tech Stack

- Java 17
- Spring Boot 3
- Spring MVC
- Thymeleaf
- Spring Data JPA
- H2 in-memory database
- Jsoup for external HTTP requests to the Hanoi University portal
- Maven for build and test

## Runtime Flow

1. The user signs in from `/login`.
2. The backend sends credentials to the Hanoi University login API and retrieves an access token.
3. The access token is stored in the server session.
4. The dashboard can synchronize course groups from the Hanoi University portal into the local H2 database.
5. The user selects courses from the dashboard and submits a batch registration request.
6. The backend calls the Hanoi University registration endpoint for each selected course.
7. Successful registrations are recorded locally for display in the dashboard.

More implementation detail is documented in [docs/architecture.md](D:/CityPulse/external-projects/Group_6_HanuAutoRegistrationCourses-professional/docs/architecture.md).

## Repository Areas

### Backend

Path: `Automatic-Registration-Course-Website/Automatic Registration Course Website BE`

Contains:

- Spring Boot application entrypoint
- MVC controllers
- service layer for Hanoi University portal communication
- JPA entities and repositories
- Thymeleaf templates for the running UI

### Frontend Mockups

Path: `Automatic-Registration-Course-Website/Automatic Registration Course Website FE`

Contains:

- static HTML screens
- PNG design exports
- UX explorations for dashboards and registration flows

These assets are design references only and are not the frontend used by the running backend application.

## Prerequisites

- JDK 17 or later
- Maven 3.9 or later

## Getting Started

### Run the application

```bash
cd "Automatic-Registration-Course-Website/Automatic Registration Course Website BE"
mvn spring-boot:run
```

Application URL:

- `http://localhost:8080`

### Run tests

```bash
cd "Automatic-Registration-Course-Website/Automatic Registration Course Website BE"
mvn test
```

## Configuration

Main runtime configuration is stored in:

- `src/main/resources/application.properties`

Current defaults:

- server port: `8080`
- database: in-memory H2
- H2 console: enabled at `/h2-console`
- JPA schema mode: `update`
- Thymeleaf cache: disabled for local development

## Known Limitations

- `dropCourseOnPortal()` is currently a placeholder and does not call a real Hanoi University drop endpoint.
- The local H2 database is in-memory, so synchronized data is lost after restart.
- External API calls currently have minimal resilience and minimal structured error reporting.
- The codebase is still organized like an academic prototype in a few places, especially around naming and design asset layout.

## Suggested Next Improvements

1. Rename repository folders to shorter production-style names such as `backend` and `design`.
2. Add validation and transaction boundaries for batch registration.
3. Introduce DTOs and structured exception handling for portal responses.
4. Add integration tests around login, sync, and registration flows.
5. Replace the in-memory H2 profile with a persistent development database profile.
6. Add CI, formatting checks, and a contribution guide.

## Status

This repository is suitable for:

- code reading
- feature prototyping
- architecture cleanup
- backend refactoring practice

It is not yet ready for:

- production deployment
- unattended automatic registration
- handling real-world operational failures safely
