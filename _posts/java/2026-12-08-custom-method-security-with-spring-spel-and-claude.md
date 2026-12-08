---
layout: post
title: "Custom Method Security with Spring SpEL and Claude Code"
date: 2026-12-08
type: how-to
summary: "Enhance Spring Boot method security using custom SpEL expressions and Claude Code for efficient implementation."
image: "assets/images/placeholder.jpg"
tags:
  - java
  - spring
  - claude-code
  - devtools
---



![Custom Method Security with Spring SpEL and Claude Code](assets/images/placeholder.jpg)



You've meticulously crafted a Spring Boot application, and now it's time to lock down sensitive operations. While Spring Security provides robust authentication and authorization, defining granular, method-level permissions for specific user roles or attributes can sometimes lead to verbose and less readable `@PreAuthorize` annotations. Imagine needing to check not only if a user has a "MANAGER" role but also if they are requesting data related to their own department. This is where custom `PermissionEvaluator` implementations shine, and Claude Code can help you implement them swiftly.

By creating a custom `PermissionEvaluator`, you can delegate complex authorization logic to a separate, testable component. This evaluator can then be invoked from your `@PreAuthorize` annotations using SpEL's `hasPermission` function. For instance, you might define a `DepartmentPermissionEvaluator` that checks if a user has permission to access a `Department` object based on their `userId` and the department's `managerId`. This keeps your controllers and services cleaner and your security logic centralized and reusable.

To integrate this with Claude Code, you can describe your desired `PermissionEvaluator` and the corresponding `@PreAuthorize` annotations. Claude Code can then assist in generating the boilerplate for the `PermissionEvaluator` interface implementation, the Spring Security configuration to register it, and the method-level annotations. For example, you might provide a prompt like: "Generate a Spring Security `PermissionEvaluator` for a `Department` object. It should allow access if the user ID matches the department's manager ID or if the user has an 'ADMIN' role. Also, create a sample `@PreAuthorize` annotation using `hasPermission` for a `getDepartmentById` method."

Here’s a glimpse of how such an evaluator and its usage might look. The critical piece is registering your custom evaluator with Spring Security’s configuration. A common pattern is to extend `WebSecurityConfigurerAdapter` (or use the SecurityFilterChain bean definition in Spring Boot 2.7+) and ensure your custom `PermissionEvaluator` is a Spring bean. A potential gotcha is ensuring your `PermissionEvaluator` has access to the necessary domain objects (like `Department`) and the `Authentication` object within its `hasPermission` method. You'll need to correctly cast the `principal` from the `Authentication` object to your custom user details object to access user-specific attributes like `userId`.

```java
// Example Custom Permission Evaluator
@Component
public class DepartmentPermissionEvaluator implements PermissionEvaluator {

    @Override
    public boolean hasPermission(Authentication authentication, Object targetDomainObject, Object permission) {
        if (targetDomainObject instanceof Department) {
            Department department = (Department) targetDomainObject;
            // Assuming CustomUserDetails is your principal object
            CustomUserDetails user = (CustomUserDetails) authentication.getPrincipal();
            return user.getUserId().equals(department.getManagerId()) || user.hasRole("ADMIN");
        }
        return false;
    }

    @Override
    public boolean hasPermission(Authentication authentication, Serializable targetId, String targetType, Object permission) {
        // This overload is for when you only have the ID and type, not the object itself.
        // You'd typically fetch the object here and then call the other hasPermission method.
        return false; // Implement as needed
    }
}

// Example Service Method with @PreAuthorize
@Service
public class DepartmentService {

    @PreAuthorize("#department.managerId == principal.userId or hasRole('ADMIN')") // Standard SpEL
    public Department getDepartmentDetails(@P("department") Department department) {
        // ... logic to retrieve department details
        return department;
    }

    // Or using the custom evaluator:
    @PreAuthorize("hasPermission(#department, 'read')")
    public Department getDepartmentDetailsWithEvaluator(@P("department") Department department) {
        // ... logic to retrieve department details
        return department;
    }
}
```

**Try it:** Use Claude Code to generate a basic `PermissionEvaluator` for a `Product` entity, checking if the logged-in user's ID matches the product's `ownerId`.
