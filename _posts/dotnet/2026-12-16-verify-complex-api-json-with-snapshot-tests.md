---
layout: post
title: "Verify Complex API JSON with Snapshot Tests"
date: 2026-12-16
type: how-to
summary: "Ensure your ASP.NET Core API JSON responses remain consistent using Claude Code and snapshot testing."
image: "assets/images/placeholder.jpg"
tags:
  - dotnet
  - csharp
  - claude-code
  - devtools
  - mcp
---



![Verify Complex API JSON with Snapshot Tests](assets/images/placeholder.jpg)



API development in ASP.NET Core often involves complex, evolving JSON payloads. Manually verifying every field in these deeply nested structures is not only time-consuming but also a breeding ground for subtle errors. Snapshot testing provides an elegant solution: capture the expected JSON output once, and then automatically compare subsequent responses against this established baseline. This drastically reduces the burden of regression testing for your API's data contracts.

Integrating snapshot testing into your ASP.NET Core projects is straightforward with the `Verify` library. You'll need to add the appropriate `Verify` NuGet package for your testing framework (e.g., `Verify.NUnit`, `Verify.MSTest`, `Verify.XUnit`) and `Verify.Http` to your test project. With these in place, testing an API endpoint becomes a matter of making the HTTP request and passing the response to `Verify`. For instance, if your `/api/users` endpoint returns a list of user objects, each with nested `Address` and `Orders` properties, a single `Verify` call handles all assertions.

Here's a practical example using NUnit:

```csharp
using NUnit.Framework;
using Verify.NUnit;
using System.Net.Http;
using Microsoft.AspNetCore.Mvc.Testing;
using System.Threading.Tasks;

[TestFixture]
public class UserApiSnapshotTests : IClassFixture<WebApplicationFactory<Program>>
{
    private readonly WebApplicationFactory<Program> _factory;

    public UserApiSnapshotTests(WebApplicationFactory<Program> factory)
    {
        _factory = factory;
    }

    [Test]
    public async Task GetUsers_ReturnsExpectedSnapshot()
    {
        var client = _factory.CreateClient();
        var response = await client.GetAsync("/api/users"); // Ensure this endpoint exists in your application

        response.EnsureSuccessStatusCode(); // Verifies HTTP status is 2xx

        // Verify the entire JSON response against a snapshot
        await Verify(response).UseParameters("users-list"); // A descriptive parameter helps manage multiple snapshots
    }
}
```

A critical aspect of snapshot testing to understand is its strictness. Any deviation in the JSON output, no matter how minor or intentional (like adding a new optional field), will cause the test to fail. This isn't a bug; it's a feature designed to highlight changes to your API's data contract. You are then prompted to review the discrepancy and explicitly update the snapshot file if the change is acceptable. This forces a deliberate acceptance of API evolution, preventing unexpected regressions.

To experience this, add the `Verify.NUnit` NuGet package to your test project and run the `GetUsers_ReturnsExpectedSnapshot` test. You'll find a `users-list.verified.json` file generated in your test's output directory. Modify your `/api/users` controller's response and re-run the test to observe the failure, then update the snapshot to pass. This process elegantly manages the complexity of API JSON verification, saving significant development and testing overhead.
