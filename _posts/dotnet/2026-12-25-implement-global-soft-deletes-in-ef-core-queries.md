---
layout: post
title: "Implement Global Soft Deletes in EF Core Queries"
date: 2026-12-25
type: how-to
summary: "Learn to easily filter out soft-deleted entities from all EF Core queries globally using a convention."
image: "assets/images/placeholder.jpg"
tags:
  - dotnet
  - csharp
  - productivity
  - devtools
---



![Implement Global Soft Deletes in EF Core Queries](assets/images/placeholder.jpg)



Implementing "soft delete" – marking records as deleted instead of physically removing them – is a common application requirement. Without a centralized approach, developers often resort to manually adding `.Where(e => !e.IsDeleted)` to every query. This not only becomes repetitive and tedious but also significantly increases the risk of overlooking a query and exposing deleted data. Entity Framework Core (EF Core) offers a robust solution through global query filters, which automatically apply conditions to queries for specific entity types.

Global query filters are a powerful feature in EF Core that allows you to define a default filter for all queries targeting an entity. This is most effectively achieved by establishing a common base class for your entities that includes a soft-delete indicator property, such as `IsDeleted`. By convention within your `DbContext`, you then instruct EF Core to apply this filter automatically. This ensures consistency and reduces boilerplate code across your application.

To implement this, first define a base class that your entities can inherit from:

```csharp
using System;
using System.ComponentModel.DataAnnotations; // Required for attribute usage

public abstract class AuditableEntity
{
    [Required]
    public bool IsDeleted { get; set; }

    // Other common auditing properties
    public DateTimeOffset CreatedAt { get; set; } = DateTimeOffset.UtcNow;
    public DateTimeOffset? UpdatedAt { get; set; }
    public Guid? CreatedBy { get; set; }
    public Guid? UpdatedBy { get; set; }
}

public class Product : AuditableEntity
{
    public int Id { get; set; }
    public string Name { get; set; }
    public decimal Price { get; set; }
}
```

Next, in your `DbContext`, override the `OnModelCreating` method to apply the global filter:

```csharp
using Microsoft.EntityFrameworkCore;
using System.Linq.Expressions;
using System.Reflection; // Required for PropertyInfo and other reflection methods

public class ApplicationDbContext : DbContext
{
    public DbSet<Product> Products { get; set; }

    public ApplicationDbContext(DbContextOptions<ApplicationDbContext> options) : base(options) { }

    protected override void OnModelCreating(ModelBuilder modelBuilder)
    {
        // Apply the global soft delete filter to all entities inheriting from AuditableEntity
        modelBuilder.ApplyGlobalSoftDeleteFilter();

        base.OnModelCreating(modelBuilder);
    }
}

// Extension method to apply the filter
public static class EfCoreExtensions
{
    public static void ApplyGlobalSoftDeleteFilter(this ModelBuilder modelBuilder)
    {
        // Get all entity types from the model
        var entityTypes = modelBuilder.Model.GetEntityTypes();

        foreach (var entityType in entityTypes)
        {
            // Check if the entity type is a descendant of AuditableEntity
            if (typeof(AuditableEntity).IsAssignableFrom(entityType.ClrType))
            {
                // Construct the filter expression: entity => !entity.IsDeleted
                var parameter = Expression.Parameter(entityType.ClrType, "entity");
                var property = Expression.Property(parameter, "IsDeleted");
                var not = Expression.Not(property);
                var lambda = Expression.Lambda(not, parameter);

                // Apply the query filter to the entity type
                entityType.SetQueryFilter(lambda);
            }
        }
    }
}
```
This configuration ensures that any query targeting an entity derived from `AuditableEntity` will implicitly include `!IsDeleted` in its `WHERE` clause. The `IsDeleted` property is checked at the expression tree level, which EF Core then translates into the appropriate SQL `WHERE` clause. This mechanism works by intercepting the query generation process and injecting the filter before the SQL is executed.

A crucial consideration for global query filters is how to bypass them when necessary. For scenarios like administrative dashboards or data recovery, you might need to retrieve deleted items. EF Core provides the `.IgnoreQueryFilters()` method for this explicit purpose. When applied to a query, it temporarily disables all global query filters for that specific query. This allows for targeted retrieval of soft-deleted records without altering the default behavior of other queries.
