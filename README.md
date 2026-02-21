# Fruit Service

A minimal Spring Boot demo application that shows component scanning and dependency injection using an `Apple` bean.

## What it contains

- **Boot application entrypoint**: `FruitServiceApplication` boots the Spring context.
- **A simple component bean**: `Apple` is annotated with `@Component`, so Spring auto-detects and registers it.
- **A context test**: `FruitServiceApplicationTests` autowires `Apple` and calls `printApple()` to confirm the bean is created and usable in the test context.

## Tech stack

- Java 8
- Spring Boot `2.0.5.RELEASE`
- Maven Wrapper (`mvnw`)
- JUnit 4 + Spring Test

## Run tests

```bash
bash mvnw test
```

> Note: the Maven wrapper downloads Maven on first run, so network access is required.
