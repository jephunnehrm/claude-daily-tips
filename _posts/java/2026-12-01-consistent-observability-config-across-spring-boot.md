---
layout: post
title: "Consistent Observability Config Across Spring Boot Apps"
date: 2026-12-01
type: how-to
summary: "Standardize tracing, metrics, and logging in your Spring Boot projects with a custom starter."
image: "/claude-daily-tips/assets/images/java-2026-12-01-consistent-observability-config-across-spring-boot.jpg"
tags:
  - java
  - spring
  - devtools
  - claude-code
  - productivity
---



![Consistent Observability Config Across Spring Boot Apps](/claude-daily-tips/assets/images/java-2026-12-01-consistent-observability-config-across-spring-boot.jpg)



As seasoned Java developers crafting microservices with Spring Boot, we've all felt the sting of configuration sprawl. Ensuring consistent observability – from OpenTelemetry tracing and Micrometer metrics to Logback logging – across a growing fleet of applications is a persistent, often tedious, and frankly, error-prone endeavor. Manually replicating configurations across projects breeds subtle discrepancies, hindering our ability to effectively correlate issues and aggregate critical telemetry data. This is precisely where a custom Spring Boot starter becomes an invaluable ally, offering a centralized and opinionated approach to defining and enabling these essential observability features.

Our goal is to build a simple, yet effective, Spring Boot starter that streamlines OpenTelemetry configuration for distributed tracing. We'll tap into Spring Boot's powerful auto-configuration mechanism to provide sensible defaults while gracefully allowing individual applications to override them when specific needs arise. For demonstration purposes, we'll package this starter as a `com.example.observability:java-observability-starter` artifact. The magic of auto-configuration is invoked via the `META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports` file (or `META-INF/spring.factories` for older Spring Boot versions):

```properties
com.example.observability.autoconfigure.ObservabilityAutoConfiguration
```

The core of our starter lies in its auto-configuration class, which defines the necessary beans to set up OpenTelemetry. Here's a look at a foundational implementation:

```java
package com.example.observability.autoconfigure;

import io.opentelemetry.api.OpenTelemetry;
import io.opentelemetry.api.trace.Tracer;
import io.opentelemetry.exporter.logging.LoggingSpanExporter;
import io.opentelemetry.sdk.OpenTelemetrySdk;
import io.opentelemetry.sdk.trace.SdkTracerProvider;
import io.opentelemetry.sdk.trace.export.BatchSpanProcessor; // Corrected import
import io.opentelemetry.sdk.trace.export.SpanExporter; // Corrected import
import org.springframework.beans.factory.ObjectProvider;
import org.springframework.boot.autoconfigure.condition.ConditionalOnClass;
import org.springframework.boot.autoconfigure.condition.ConditionalOnMissingBean;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;

@Configuration(proxyBeanMethods = false)
@ConditionalOnClass(OpenTelemetry.class)
public class ObservabilityAutoConfiguration {

    /**
     * Configures the OpenTelemetry SDK with a basic tracer provider and span processor.
     * It prioritizes using an OTLP exporter if configured, otherwise falls back to logging.
     */
    @Bean
    @ConditionalOnMissingBean
    public OpenTelemetry openTelemetry(ObjectProvider<SpanExporter> spanExporters) {
        SpanExporter exporter = spanExporters.getIfAvailable(() -> new LoggingSpanExporter());

        SdkTracerProvider tracerProvider = SdkTracerProvider.builder()
                .addSpanProcessor(BatchSpanProcessor.builder(exporter).build()) // Using BatchSpanProcessor for efficiency
                .build();

        return OpenTelemetrySdk.builder()
                .setTracerProvider(tracerProvider)
                .build();
    }

    @Bean
    @ConditionalOnMissingBean
    public Tracer tracer(OpenTelemetry openTelemetry) {
        // The tracer name should ideally be configurable, defaulting to a sensible value.
        // For a production-ready starter, this would be driven by application properties.
        return openTelemetry.getTracer("com.example.observability.starter");
    }
}
```

A critical "gotcha" with this initial setup is the default `LoggingSpanExporter`. While invaluable for development, it's entirely unsuitable for production environments where you'd typically integrate with an OTLP exporter to send traces to a backend like Jaeger or Prometheus. Furthermore, the tracer name is hardcoded; a more robust starter would expose properties to allow developers to easily customize this, aligning with their application's service name. By building this starter, we're not just automating configuration; we're establishing a baseline for consistent observability practices, enabling easier adoption and reducing the cognitive load on development teams.
