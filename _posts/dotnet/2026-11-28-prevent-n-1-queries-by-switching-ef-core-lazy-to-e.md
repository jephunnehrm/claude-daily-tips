---
layout: post
title: "Prevent N+1 Queries by Switching EF Core Lazy to Eager Loading"
date: 2026-11-28
type: how-to
summary: "Learn to transition from EF Core lazy loading to explicit eager loading using Claude Code to avoid performance pitfalls."
image: "/claude-daily-tips/assets/images/dotnet-2026-11-28-prevent-n-1-queries-by-switching-ef-core-lazy-to-e.jpg"
tags:
  - dotnet
  - csharp
  - claude-code
  - productivity
  - devtools
---



![Prevent N+1 Queries by Switching EF Core Lazy to Eager Loading](/claude-daily-tips/assets/images/dotnet-2026-11-28-prevent-n-1-queries-by-switching-ef-core-lazy-to-e.jpg)



Fetching a list of entities from your database with Entity Framework Core often leads to a familiar performance bottleneck: the N+1 query problem. This occurs when you iterate through a collection of parent entities, and for each parent, EF Core executes a separate query to fetch its related child entities or navigation properties, especially when lazy loading is enabled. This can quickly escalate into hundreds or thousands of database round trips, severely impacting your application's responsiveness as your data volume grows. The standard and effective solution is to transition from implicit lazy loading to explicit eager loading, ensuring all required data is retrieved in a single, optimized database query.

This transition can be significantly streamlined with tools like Claude Code. The `claude` CLI can analyze your existing EF Core `DbContext` to pinpoint patterns where lazy loading is likely to cause N+1 issues. It can then suggest, and in many cases, automatically refactor your code to use the `.Include()` and `.ThenInclude()` methods. This effectively transforms implicit lazy loads into explicit eager loads by understanding your entity relationships and how they are accessed within your data retrieval logic.

Consider a typical scenario involving `Order` entities, each with a collection of `OrderItem`s. A service might initially fetch orders and then, within a loop, access the `OrderItems` for each:

```csharp
// Assuming DbContext is configured for lazy loading
var orders = await _context.Orders.ToListAsync();
foreach (var order in orders)
{
    // N+1 problem: This line triggers a separate query for each order to load its OrderItems
    var itemCount = order.OrderItems.Count;
    Console.WriteLine($"Order {order.Id} has {itemCount} items.");
}
```

Claude Code can detect this access pattern and suggest or apply a refactoring command. For instance, the `claude refactor ef-lazy-loading` command can analyze the context, identify the `Order` entity, and target the `OrderItems` collection for inclusion. This leads to a refactored query that preemptively fetches all related `OrderItems` in one go:

```csharp
var orders = await _context.Orders
    .Include(o => o.OrderItems) // Explicitly eager load OrderItems for all orders
    .ToListAsync();

foreach (var order in orders)
{
    // Accessing already loaded data, avoiding N+1 queries
    var itemCount = order.OrderItems.Count;
    Console.WriteLine($"Order {order.Id} has {itemCount} items.");
}
```

However, it's crucial to recognize that while eager loading resolves N+1 queries, *over-eager loading* can introduce its own set of performance issues. Including too many related entities, or very deeply nested ones, can result in fetching excessive data, increasing memory consumption and potentially slowing down the initial query execution. Claude Code can help identify opportunities, but understanding your specific data access needs for each operation is paramount. Always profile your application’s performance after implementing such changes, as blindly eager loading every relationship can be counterproductive.
