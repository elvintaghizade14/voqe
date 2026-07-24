# Voqe Roadmap

## Phase 0: Foundation & Standards

* [x] Initialize Git repository, configure authentication and signing `SSH` keys, check verified commit
* [x] Initialize `.github/` and add `PULL_REQUEST_TEMPLATE`, `FEATURE_REQUEST`, `CODEOWNERS` templates
* [x] Attach initial `.gitignore`, `LICENSE`, `README` files and populate
* [x] Initialize `docs/` folder, populate `prd/`, `adr/`, `tdd/` directories
    * [x] Generate comprehensive `Documentation Guide` for `docs/` directory
    * [x] Create well-structured, professional `PRD Template` under `./docs/prd/`
    * [x] Create well-structured, professional `ADR Template` under `./docs/adr/`
    * [x] Create well-structured, professional `TDD Template` under `./docs/tdd/`
* [x] Initialize CONTRIBUTING template for contributions and structure it
* [x] Establish enterprise build foundation, toolchains, and quality infrastructure
    * [x] Configure multi-module `settings.gradle` separating shared libraries (`common-*`) and runnable microservices (`services:*`) alongside Foojay toolchain resolver
    * [x] Implement centralized version catalog (`libs.versions.toml`) for Spring Boot, Spring Cloud, plugins, and testing tools
    * [x] Configure enterprise root `build.gradle` with strict static analysis (Checkstyle, SpotBugs, Error Prone, Spotless, SonarQube)
    * [x] Implement automated JaCoCo test coverage reports and strict verification threshold gates (minimum 81%)
    * [x] Configure Gradle wrapper (Gradle 9.6.1) and secure supply-chain dependency verification (`verification-metadata.xml`)
    * [x] Enforce Java 21 toolchain for the Gradle daemon via `gradle-daemon-jvm.properties`[cite: 1]
    * [x] Set up automated GitHub Actions CI pipeline (`ci.yml`) for continuous build verification and quality gating

## Phase 1: The Walking Skeleton (v0.1)

* [ ] Implement core shared utility and domain libraries (`common-core`, `common-web`, `common-messaging`)
* [ ] Initialize runnable microservice structure under `services/` (e.g., `order-service`, `payment-service`)
* [ ] Establish database persistence layers, data migrations, and event-driven messaging pipelines (RabbitMQ)
* [ ] Integrate observability packages (Micrometer, OpenTelemetry, structured JSON logging encoders)
* [ ] Write architectural compliance tests using ArchUnit to enforce clean layering boundaries
