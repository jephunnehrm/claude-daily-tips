---
layout: post
title: "Secure Sliding Sessions with Anti-Forgery"
date: 2026-12-03
type: how-to
summary: "Protect your ASP.NET Core applications by combining secure sliding session cookies with anti-forgery token validation using Claude Code."
image: "assets/images/placeholder.jpg"
tags:
  - dotnet
  - csharp
  - claude-code
  - productivity
---



![Secure Sliding Sessions with Anti-Forgery](assets/images/placeholder.jpg)



Balancing robust security with a seamless user experience is a perpetual challenge for .NET web developers. Maintaining the integrity of user sessions, especially during sensitive operations, is non-negotiable. Sliding sessions, a common pattern where session cookie expiration is extended on each user interaction, offer a good user experience but introduce a significant security vulnerability: Cross-Site Request Forgery (CSRF). Without adequate protection, these extended sessions can be exploited by attackers to trick users into performing unintended actions. This is precisely where the integration of anti-forgery token validation becomes indispensable.

ASP.NET Core provides elegant, built-in mechanisms for both session management and anti-forgery token handling. To implement sliding sessions, you'll configure session state in `Program.cs` (or `Startup.cs` in older versions) to enable the desired sliding expiration. Concurrently, you must register the `AddAntiforgery` service and then leverage the injected `IAntiforgery` service to generate tokens for your forms and critically, validate these tokens on incoming requests. The critical element is ensuring these two security measures work in concert.

Configuring this involves adding services and middleware to your application's pipeline. `builder.Services.AddSession` sets up session state, and options like `IdleTimeout`, `Cookie.HttpOnly`, `Cookie.SecurePolicy`, and `Cookie.SameSite` are crucial for both security and compliance (e.g., `IsEssential = true` for GDPR). `builder.Services.AddAntiforgery` configures how tokens are generated and named. The order of middleware is vital: `app.UseSession()` should precede routing and endpoint execution to make session data available, and `app.UseAntiforgery()` must also be placed before routing and endpoints to intercept and validate incoming requests for their tokens.

```csharp
// In Program.cs
builder.Services.AddDistributedMemoryCache(); // Or another distributed cache
builder.Services.AddSession(options =>
{
    options.IdleTimeout = TimeSpan.FromMinutes(20);
    options.Cookie.IsEssential = true; // Important for GDPR
    options.Cookie.HttpOnly = true;
    options.Cookie.SecurePolicy = CookieSecurePolicy.Always; // Use Always in production with HTTPS
    options.Cookie.SameSite = SameSiteMode.Strict; // Or Lax, depending on your needs
    options.Cookie.Name = ".MyWebApp.Session";
    options.Cookie.Path = "/";
    options.Cookie.MaxAge = TimeSpan.FromMinutes(20); // Sets the cookie's Max-Age attribute
});

builder.Services.AddAntiforgery(options =>
{
    options.HeaderName = "X-CSRF-TOKEN"; // Common header name for AJAX requests
    options.FormFieldName = "__RequestVerificationToken"; // Default form field name
    // For basic token validation, RequireSymmetricSecurityKey is not needed.
    // It's relevant when using JWTs or other symmetric key-based token generation.
});

var app = builder.Build();

// ... other middleware

app.UseSession();
app.UseAntiforgery(); // Validates tokens for requests that have the antiforgery cookie

// ... other middleware
```

A common oversight when implementing sliding sessions with anti-forgery tokens is failing to correctly include the token on all state-changing requests, particularly AJAX calls. For client-side JavaScript, this means the script must read the token (typically from a hidden form field or the antiforgery cookie itself) and append it to the request headers (e.g., `X-CSRF-TOKEN`). If the token is missing, malformed, or mismatched, the ASP.NET Core framework will reject the request, usually with a 400 Bad Request status code. This happens because the `UseAntiforgery` middleware inspects incoming requests for the expected token, comparing it against the token stored in the user's antiforgery cookie. If the validation fails, the request is terminated before it even reaches your application logic, effectively thwarting CSRF attempts.
