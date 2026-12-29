---
layout: post
title: "Enforce Hexagonal Architecture Package Rules with Claude Code"
date: 2026-12-29
type: how-to
summary: "Automatically ensure your Hexagonal Architecture's layered separation using ArchUnit and Claude Code."
image: "/claude-daily-tips/assets/images/java-2026-12-29-enforce-hexagonal-architecture-package-rules-with.jpg"
tags:
  - java
  - spring
  - junit
  - claude-code
  - productivity
---



![Enforce Hexagonal Architecture Package Rules with Claude Code](/claude-daily-tips/assets/images/java-2026-12-29-enforce-hexagonal-architecture-package-rules-with.jpg)



As Spring Boot applications scale, maintaining strict architectural boundaries becomes a significant challenge. A common pitfall is the unintended leakage of infrastructure concerns, like database access or external API calls, into the core domain logic. This tight coupling hinders testability and makes refactoring a perilous undertaking. To combat this, we can leverage ArchUnit, a powerful Java testing library for architectural validation, to enforce these boundaries.

ArchUnit allows us to codify architectural rules directly within our Java codebase. For Hexagonal Architecture, a fundamental rule is to prevent outward dependencies from violating the core's isolation. Specifically, we aim to ensure that classes within our `domain` or `application` layers do not import from `infrastructure` or `adapters` layers. These rules can be expressed as JUnit 5 tests. Consider this example, enforcing that the `domain` package must not depend on anything outside of itself and the `application` package:

```java
import com.tngtech.archunit.core.domain.JavaClasses;
import com.tngtech.archunit.core.importer.ClassFileImporter;
import com.tngtech.archunit.lang.ArchRule;
import org.junit.jupiter.api.Test;

import static com.tngtech.archunit.library.ArchitecturalTest.layeredArchitecture;

public class HexagonalArchitectureTest {

    @Test
    void domainShouldBeIsolated() {
        JavaClasses importedClasses = new ClassFileImporter().importPackages("com.example.myapp"); // Replace with your base package

        ArchRule rule = layeredArchitecture()
            .layer("domain").definedBy("..domain..")
            .layer("application").definedBy("..application..")
            .whereLayer("domain").mayOnlyBeAccessedByLayers("application")
            .whereLayer("application").mayOnlyBeAccessedByLayers("application"); // Allows application to depend on itself

        rule.check(importedClasses);
    }
}
```
This rule explicitly defines the expected layer relationships, enforcing that the `domain` can only be accessed by `application`, and `application` can only access itself, effectively preventing inbound dependencies from external layers.

While ArchUnit excels at defining precise rules, manually authoring and maintaining them can become tedious, especially in large, evolving codebases. This is where AI assistants like Claude Code can significantly streamline the process. By describing your desired architectural constraints – for instance, "Write an ArchUnit rule to prevent the `api` layer from depending on the `persistence` layer in a Spring Boot application" – Claude Code can generate initial rule definitions, reducing the boilerplate and accelerating the adoption of architectural checks.

A crucial consideration when implementing architectural tests is their ongoing maintenance. As projects evolve, refactoring package structures or introducing new libraries can inadvertently lead to broken dependencies, causing these tests to become brittle and produce false positives. Therefore, it's essential to regularly review and update your ArchUnit rules. Integrating these tests into your CI/CD pipeline ensures that violations are caught early, preventing architectural drift.

**Try it:** Ask Claude Code to generate an ArchUnit rule that prevents your `api` package from depending on your `database` package in a typical Spring Boot setup.
