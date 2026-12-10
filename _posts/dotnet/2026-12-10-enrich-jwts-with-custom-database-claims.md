---
layout: post
title: "Enrich JWTs with Custom Database Claims"
date: 2026-12-10
type: how-to
summary: "Dynamically add user-specific data to JWTs for enhanced authorization logic."
image: "assets/images/placeholder.jpg"
tags:
  - dotnet
  - csharp
---



![Enrich JWTs with Custom Database Claims](assets/images/placeholder.jpg)



Many .NET applications need more than just basic user identity in their JWTs. Storing application-specific roles, permissions, or feature flags in a database is common for fine-grained authorization. Manually adding these with every token issuance leads to duplicated logic and potential inconsistencies. This is precisely where custom claims transformation, leveraging ASP.NET Core's `IClaimsTransformation` interface, shines. It allows you to dynamically enrich JWTs with data from your store *after* a user has successfully authenticated but *before* authorization logic is applied, ensuring claims are readily available.

The `IClaimsTransformation` interface provides a powerful hook to intercept the `ClaimsPrincipal` generated during authentication. By implementing this interface, you can inspect the existing claims (like the user ID), query your data store for additional user attributes, and then add these as new claims to the `ClaimsPrincipal`. For instance, after a user logs in, you could query your user profile table for their department and add a `"department"` claim to their security principal. This claim then gets serialized into the JWT, accessible for validation and authorization checks in subsequent requests without requiring additional database round trips within your API endpoints.

To implement this, you'll typically need a service responsible for fetching the necessary data from your database and your custom `IClaimsTransformation` implementation. It's crucial to register your custom transformer in your application's dependency injection container. The transformation process occurs seamlessly within the ASP.NET Core authentication pipeline. Because it happens after the initial authentication but before authorization, you can reliably use the initially established claims (e.g., `ClaimTypes.NameIdentifier`) to look up and add more specific claims based on your application's data model.

Here's a basic example illustrating how to achieve this. In a real-world scenario, you would inject your `DbContext` or a repository to interact with your database.

```csharp
using Microsoft.AspNetCore.Authentication;
using Microsoft.AspNetCore.Http;
using System.Security.Claims;
using System.Threading.Tasks;

// Assume MyDbContext is registered and available via DI
// public class MyDbContext : DbContext { ... }

public class CustomDatabaseClaimsTransformer : IClaimsTransformation
{
    private readonly MyDbContext _context; // Injected DbContext

    // Constructor injection for the DbContext
    public CustomDatabaseClaimsTransformer(MyDbContext context)
    {
        _context = context ?? throw new ArgumentNullException(nameof(context));
    }

    public async Task<ClaimsPrincipal> TransformAsync(ClaimsPrincipal principal)
    {
        // Ensure the principal is not null and has an authenticated identity
        if (principal?.Identity is not ClaimsIdentity identity || !identity.IsAuthenticated)
        {
            return principal; // No transformation needed if not authenticated
        }

        // Find the user identifier claim
        var userIdClaim = identity.FindFirst(ClaimTypes.NameIdentifier);
        if (userIdClaim == null || string.IsNullOrEmpty(userIdClaim.Value))
        {
            // User ID not found, cannot proceed with database lookup
            return principal;
        }

        // Retrieve user details from the database based on the user ID
        var user = await _context.Users.FindAsync(userIdClaim.Value);

        // Add custom claims if the user is found and active
        if (user != null && user.IsActive) // Assuming User model has IsActive property
        {
            // Add custom claims, e.g., department, tenant ID, roles, etc.
            identity.AddClaim(new Claim("department", user.Department)); // Assuming User model has Department property
            identity.AddClaim(new Claim("tenantId", user.TenantId));     // Assuming User model has TenantId property

            // You can also add roles if they are not already present
            // foreach (var role in user.Roles)
            // {
            //     if (!identity.HasClaim(ClaimTypes.Role, role))
            //     {
            //         identity.AddClaim(new Claim(ClaimTypes.Role, role));
            //     }
            // }
        }

        return principal;
    }
}
```

A significant potential gotcha is performance. If your database lookup is slow, it can introduce considerable latency to every authenticated request. Mitigate this by implementing caching strategies for frequently accessed claims or by optimizing your database queries. Furthermore, be judicious about what data you embed in JWTs; only include claims that are strictly necessary for authorization purposes to maintain security and minimize token size.

To utilize this, register `CustomDatabaseClaimsTransformer` in your `Program.cs` (or `Startup.cs` for older .NET versions) and observe the enriched JWT payload after a successful login. This pattern effectively bridges the gap between your application's data model and the claims-based authorization system, offering a scalable and maintainable solution.
