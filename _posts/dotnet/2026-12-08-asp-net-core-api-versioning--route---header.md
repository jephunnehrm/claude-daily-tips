---
layout: post
title: "ASP.NET Core API Versioning: Route & Header"
date: 2026-12-08
type: how-to
summary: "Implement API versioning using route prefixes and Accept headers in ASP.NET Core with Claude Code."
image: "/claude-daily-tips/assets/images/dotnet-2026-12-08-asp-net-core-api-versioning--route---header.jpg"
tags:
  - dotnet
  - csharp
  - claude-code
  - productivity
---



![ASP.NET Core API Versioning: Route & Header](/claude-daily-tips/assets/images/dotnet-2026-12-08-asp-net-core-api-versioning--route---header.jpg)



Effectively managing API versions is a persistent challenge for .NET developers. Introducing breaking changes requires a strategy that allows for evolution without disrupting existing client applications. ASP.NET Core offers robust mechanisms for API versioning, with a particularly effective approach being the combination of route prefixing and content negotiation via the `Accept` header. This dual strategy enables clients to signal their desired API version either directly in the URL, like `/api/v1/products`, or by providing a custom media type within the `Accept` header, such as `Accept: application/vnd.myapi.v1+json`.

Implementing this strategy typically involves registering your API versions within `Program.cs` and creating distinct controllers for each version. For route-based versioning, you'll leverage route templates like `[Route("api/v{version:apiVersion}/[controller]")]`. When opting for header-based negotiation, you'll use the `[Produces]` attribute on your controllers or specific actions, specifying a custom media type. This pattern ensures that the correct controller and API version are invoked based on the client's request.

The foundational setup in `Program.cs` is crucial for both registering API versions and integrating Swagger UI to document them effectively. This involves configuring `Microsoft.AspNetCore.Mvc.ApiExplorer` and `Asp.Versioning.ApiExplorer`, particularly by setting `ReportApiVersions = true` and defining a clear `GroupNameFormat` for your versioned endpoints. The provided code snippet demonstrates how to inject the `IApiVersionDescriptionProvider` and dynamically generate Swagger endpoints for each registered API version, ensuring discoverability.

A notable pitfall with header-based versioning is its reduced discoverability for consumers. Without explicit documentation or guidance, clients might inadvertently use the default API version, unaware of their ability to negotiate specific versions via the `Accept` header. It's imperative to provide clear documentation and potentially implement default responses that subtly guide users towards understanding and utilizing version negotiation. For instance, if your DTOs rely on Newtonsoft.Json, ensure you've added `builder.Services.AddControllers().AddNewtonsoftJson();` to your `Program.cs` before attempting to version your controllers.
