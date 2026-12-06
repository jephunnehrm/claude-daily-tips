---
layout: post
title: "Enforce Hexagonal Architecture with Claude Code & ArchUnit"
date: 2026-12-06
type: how-to
summary: "Prevent architectural drift in your Spring Boot apps by using Claude Code to generate ArchUnit rules for hexagonal boundaries."
image: "/claude-daily-tips/assets/images/java-2026-12-06-enforce-hexagonal-architecture-with-claude-code.jpg"
tags:
  - java
  - spring
  - claude-code
  - devtools
---



![Enforce Hexagonal Architecture with Claude Code & ArchUnit](/claude-daily-tips/assets/images/java-2026-12-06-enforce-hexagonal-architecture-with-claude-code.jpg)



As your Spring Boot application scales, maintaining architectural integrity becomes a formidable challenge. Enforcing strict boundaries, especially between your core domain logic and external concerns like databases or UI frameworks, is crucial for long-term maintainability and testability. Manually policing these boundaries through team discipline is notoriously error-prone. This is where the synergy of AI code assistants like Claude Code with robust static analysis tools such as ArchUnit offers a powerful solution. By automating the verification of your package structure, you can proactively catch architectural violations, ensuring your application’s core remains protected and its design intentions are preserved.

ArchUnit is a potent Java library that empowers you to define architectural rules directly in code, which then integrate seamlessly into your build pipeline (e.g., via Maven or Gradle). It can halt builds if these defined rules are broken, acting as an automated guardian of your architecture. While ArchUnit rules can sometimes become verbose, Claude Code excels at streamlining their creation. Instead of meticulously recalling complex syntax for package exclusions, layering, or dependency constraints, you can articulate your architectural intent—for instance, "domain and application layers must not depend on infrastructure"—and Claude Code can generate the precise ArchUnit Java code to enforce it.

Consider the common Hexagonal Architecture setup, where you might structure your project with packages like `com.example.app.domain`, `com.example.app.application`, `com.example.app.infrastructure`, and `com.example.app.adapters.web`. A fundamental principle here is to shield the `domain` and `application` layers from any direct dependencies on `infrastructure` or `adapters`. Claude Code can translate this requirement into a clear, executable ArchUnit test, ensuring that the core remains independent of external concerns.

It’s vital to acknowledge a key limitation: Claude Code generates code based on its training data and your prompts. While it's adept at producing syntactically correct and logically sound code for common architectural patterns, it may not always grasp nuanced requirements or intricate inter-package dependencies without highly specific prompting. Therefore, always meticulously review the generated ArchUnit code against your exact architectural vision to ensure accuracy and complete adherence to your design principles.

```java
// ArchUnit rule generated with Claude Code
import com.tngtech.archunit.core.domain.JavaClasses;
import com.tngtech.archunit.core.importer.ClassFileImporter;
import com.tngtech.archunit.lang.ArchRule;

import static com.tngtech.archunit.library.ArchitecturalLevelRules.layeredArchitecture;

public class HexagonalArchitectureTest {

    private static final String DOMAIN = "Domain";
    private static final String APPLICATION = "Application";
    private static final String INFRASTRUCTURE = "Infrastructure";
    private static final String ADAPTERS = "Adapters";

    @org.junit.jupiter.api.Test
    void shouldFollowHexagonalArchitecture() {
        // Import all classes within the example application package.
        // Replace "com.example.app" with your application's base package.
        JavaClasses importedClasses = new ClassFileImporter().importPackages("com.example.app");

        // Define the layers according to the hexagonal architecture principles.
        ArchRule rule = layeredArchitecture()
            .layer(DOMAIN).definedBy("com.example.app.domain..")
            .layer(APPLICATION).definedBy("com.example.app.application..")
            .layer(INFRASTRUCTURE).definedBy("com.example.app.infrastructure..")
            .layer(ADAPTERS).definedBy("com.example.app.adapters..")

            // Enforcement rules:
            // Domain layer should be isolated and not accessed by any other layer.
            .whereLayer(DOMAIN).shouldNotBeAccessedByAnyLayer()
            // Application layer can be accessed by the Domain and itself, but not by Infrastructure or Adapters.
            .whereLayer(APPLICATION).mayOnlyBeAccessedInLayers(DOMAIN, APPLICATION)
            // Infrastructure and Adapters can depend on the Application layer,
            // but should not have dependencies amongst themselves or on the Domain.
            .whereLayer(INFRASTRUCTURE).mayOnlyBeAccessedInLayers(APPLICATION, INFRASTRUCTURE)
            .whereLayer(ADAPTERS).mayOnlyBeAccessedInLayers(APPLICATION, ADAPTERS)

            // Explicitly state the architectural intent for clarity and debugging.
            .because("This rule enforces the hexagonal architecture, ensuring core domain logic remains independent of infrastructure and adapter concerns, promoting testability and maintainability.");

        // Execute the check against the imported classes.
        rule.check(importedClasses);
    }
}
```
