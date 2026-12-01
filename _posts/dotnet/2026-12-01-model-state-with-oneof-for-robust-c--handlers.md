---
layout: post
title: "Model State with OneOf for Robust C# Handlers"
date: 2026-12-01
type: how-to
summary: "Improve C# API request handling by modeling success and error states with the OneOf library and Claude Code."
image: "assets/images/placeholder.jpg"
tags:
  - dotnet
  - csharp
  - claude-code
  - productivity
  - devtools
---



![Model State with OneOf for Robust C# Handlers](assets/images/placeholder.jpg)



When building robust ASP.NET Core APIs, a frequent challenge is clearly and reliably communicating the diverse outcomes of an operation. Traditionally, APIs return `IActionResult` with varying status codes and payloads, which can quickly devolve into a tangled mess of conditional logic and ambiguous return types. This ambiguity can lead to subtle bugs and a frustrating developer experience. Discriminated unions offer a more explicit, type-safe solution by modeling these distinct outcomes with precision.

The `OneOf` NuGet package provides an elegant implementation of discriminated unions in C#. It enables a variable to hold precisely one type from a predefined set. For instance, an API endpoint designed to retrieve a user might successfully return a `UserDto` or, in the case of an error, a `ProblemDetails` object conforming to RFC 7807. This approach significantly enhances clarity and reduces the cognitive load for consumers of your API.

Consider an API controller method that fetches user data. Instead of returning a generic `IActionResult` that requires consumers to inspect status codes and response bodies, we can leverage `OneOf`. The service method returns `OneOf<UserDto, ProblemDetails>`, and the controller uses the `Match` method to elegantly transform this result into the appropriate `IActionResult`.

```csharp
using Microsoft.AspNetCore.Mvc;
using OneOf;
// Assume UserDto and ProblemDetails are defined elsewhere
// using YourApi.Models;

// Assume this is part of your API controller
[ApiController]
[Route("[controller]")]
public class UsersController : ControllerBase
{
    private readonly IUserService _userService; // Assume injected

    public UsersController(IUserService userService)
    {
        _userService = userService;
    }

    [HttpGet("{id}")]
    public async Task<IActionResult> GetUser(int id)
    {
        // Assume _userService.GetUserAsync returns OneOf<UserDto, ProblemDetails>
        OneOf<UserDto, ProblemDetails> result = await _userService.GetUserAsync(id);

        return result.Match<IActionResult>(
            userDto => Ok(userDto), // Success: HTTP 200 OK with UserDto
            problem => StatusCode(problem.Status, problem) // Failure: HTTP with ProblemDetails
        );
    }
}

// Placeholder for demonstration purposes
public class UserDto { public int Id { get; set; } public string Name { get; set; } }
public class ProblemDetails { public int Status { get; set; } public string Title { get; set; } }
public interface IUserService { Task<OneOf<UserDto, ProblemDetails>> GetUserAsync(int id); }
```

A crucial detail to remember with `OneOf` is that while it guarantees one type is present, the `Match` method requires you to explicitly handle *all* possible types. Failing to do so, especially when using `Match<TResult>(...)`, can lead to runtime exceptions, as the compiler won't inherently force exhaustive handling for non-`TResult` return types of `Match`.

To experiment, install the `OneOf` NuGet package (`dotnet add package OneOf`) and observe how your IDE's IntelliSense guides you through handling each type within a `Match` expression. This pattern not only solidifies your API's contract but also elevates the confidence and clarity of your handler logic, something beyond basic documentation.
