---
layout: post
title: "Implement API Key Auth in ASP.NET Core Middleware"
date: 2026-12-23
type: how-to
summary: "Protect your ASP.NET Core APIs with custom API key authentication using Claude Code and middleware."
image: "/claude-daily-tips/assets/images/dotnet-2026-12-23-implement-api-key-auth-in-asp-net-core-middleware.jpg"
tags:
  - dotnet
  - csharp
  - claude-code
  - productivity
  - devtools
---



![Implement API Key Auth in ASP.NET Core Middleware](/claude-daily-tips/assets/images/dotnet-2026-12-23-implement-api-key-auth-in-asp-net-core-middleware.jpg)



Securing APIs often involves validating incoming requests to ensure they originate from legitimate sources. While ASP.NET Core provides robust authentication frameworks, implementing a custom API key scheme to restrict access to specific clients can feel like reinventing the wheel with repetitive endpoint configurations. A more efficient approach is to encapsulate this logic within a dedicated middleware component that intercepts requests early in the pipeline.

Leveraging AI assistance, like Claude Code, can significantly accelerate the creation of such middleware. You can describe the desired API key validation logic—for instance, extracting a key from a specific header and comparing it against a known value. Claude Code can then generate the necessary C# code for a custom `ApiKeyAuthenticationMiddleware`. This middleware, once registered, will inspect every incoming request for a valid API key before it even reaches your application's controllers.

Here's a functional example of such middleware, generated based on a clear prompt:

```csharp
using Microsoft.AspNetCore.Http;
using Microsoft.Extensions.Logging; // Added for logging
using System.Threading.Tasks;

namespace ApiKeyAuthExample
{
    public class ApiKeyAuthenticationMiddleware
    {
        private readonly RequestDelegate _next;
        private readonly ILogger<ApiKeyAuthenticationMiddleware> _logger; // Added for logging
        private const string ApiKeyHeaderName = "X-Api-Key";
        // In a real app, this would come from configuration or a secret manager
        private readonly string _expectedApiKey; 

        public ApiKeyAuthenticationMiddleware(RequestDelegate next, ILogger<ApiKeyAuthenticationMiddleware> logger, IConfiguration configuration)
        {
            _next = next;
            _logger = logger;
            // Load from configuration
            _expectedApiKey = configuration["ApiKeySettings:SecretKey"]; 
        }

        public async Task InvokeAsync(HttpContext context)
        {
            if (string.IsNullOrEmpty(_expectedApiKey))
            {
                _logger.LogError("API Key secret is not configured.");
                context.Response.StatusCode = StatusCodes.Status500InternalServerError;
                await context.Response.WriteAsync("Server configuration error.");
                return;
            }

            if (!context.Request.Headers.TryGetValue(ApiKeyHeaderName, out var apiKey) ||
                !apiKey.Equals(_expectedApiKey))
            {
                _logger.LogWarning($"Invalid or missing API key received for path: {context.Request.Path}");
                context.Response.StatusCode = StatusCodes.Status401Unauthorized;
                await context.Response.WriteAsync("Unauthorized. API Key is missing or invalid.");
                return;
            }

            await _next(context);
        }
    }
}
```

To integrate this middleware into your ASP.NET Core application, you'd typically add it to the `Program.cs` file. The key is to ensure it's positioned *before* any middleware that performs routing or authorization, so it can validate the request at the earliest possible opportunity and short-circuit unauthorized access.

```csharp
// In Program.cs
var builder = WebApplication.CreateBuilder(args);

// Add services to the container.
builder.Services.AddControllers();
// Add API Key settings from configuration
builder.Services.AddSingleton<IConfiguration>(builder.Configuration); 

var app = builder.Build();

// Configure the HTTP request pipeline.
if (app.Environment.IsDevelopment())
{
    app.UseDeveloperExceptionPage();
}

// Add the custom middleware early in the pipeline
app.UseMiddleware<ApiKeyAuthenticationMiddleware>(); 

app.UseHttpsRedirection();
app.UseAuthorization(); // This will only be reached if the API key is valid
app.MapControllers();

app.Run();
```

A significant gotcha here is the secure management of API keys. The example demonstrates loading the key from `IConfiguration`, which is a vast improvement over hardcoding. However, in production, sensitive secrets like API keys should never reside directly in `appsettings.json`. Instead, utilize more secure mechanisms such as environment variables, User Secrets during development, or dedicated secret management solutions like Azure Key Vault, ensuring your keys are never exposed in source control or plain text configuration files.
