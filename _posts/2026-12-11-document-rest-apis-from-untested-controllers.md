---
layout: post
title: "Document REST APIs from Untested Controllers"
date: 2026-12-11
type: how-to
summary: "Quickly create OpenAPI specs for existing, undocumented .NET controllers with Claude Code."
image: "assets/images/placeholder.jpg"
tags:
  - claude-code
  - cli
  - productivity
  - dotnet
  - automation
---



![Document REST APIs from Untested Controllers](assets/images/placeholder.jpg)



Inheriting a project with a well-functioning but undocumented REST API presents a familiar, frustrating challenge. Without an OpenAPI specification, consumers face a trial-and-error integration process, and your team grapples with the inherent ambiguity for future development and maintenance. Manually reverse-engineering each endpoint, parameter, and response for large or complex APIs is a significant time drain. Claude Code offers a powerful solution by introspecting your existing, undocumented controller code and generating a robust starting point for your OpenAPI specification, dramatically accelerating this laborious task.

The core of this approach lies in Claude Code's sophisticated understanding of your C# code. It intelligently infers the structure and intent of your API by identifying HTTP methods, route and query parameters, request body types, and common response patterns directly from your controller definitions. While it cannot divine every intricate detail of your domain logic, this inference engine provides a highly accurate foundation. You'll then leverage this generated spec as a canvas, enriching it with crucial details like descriptive text, accurate example values, and more granular schema definitions, ensuring comprehensive and usable documentation.

To begin, ensure your `claude` CLI is installed and configured. The process is initiated by pointing Claude Code at your controller files. The specific command will vary based on your project structure, but a typical invocation to generate a YAML OpenAPI spec from a single controller file would be:

```bash
claude new openapi --path 'Controllers/MyApiController.cs' --output 'openapi.yaml' --language csharp
```

This command directs Claude Code to analyze `MyApiController.cs` and produce an OpenAPI specification in YAML format. The `--output` flag specifies the destination file name. A key limitation to be aware of is Claude Code's inference of basic types; for complex custom models, you'll likely need to either add explicit annotations to your C# code (e.g., using framework-specific attributes like `[OpenApiSchema]` if available) or meticulously refine the generated spec post-creation for complete fidelity.

To put this into practice, execute `claude new openapi --path './YourController.cs' --output 'api-spec.json' --language csharp` against one of your own undocumented controllers.
