---
layout: post
title: "Enhance Domain Object Testing with Custom AssertJ"
date: 2026-12-25
type: how-to
summary: "Craft reusable AssertJ assertions for complex domain aggregates, simplifying tests and improving readability."
image: "/claude-daily-tips/assets/images/java-2026-12-25-enhance-domain-object-testing-with-custom-assertj.jpg"
tags:
  - java
  - spring
  - junit
  - claude-code
  - productivity
---



![Enhance Domain Object Testing with Custom AssertJ](/claude-daily-tips/assets/images/java-2026-12-25-enhance-domain-object-testing-with-custom-assertj.jpg)



Testing complex domain aggregate objects in Spring Boot often devolves into boilerplate. Imagine a `CustomerOrder` aggregate with its `OrderItems` and `ShippingAddress`. You'll frequently find yourself writing repetitive assertions like `assertThat(order.getShippingAddress().getCity()).isEqualTo("London")` and `assertThat(order.getShippingAddress().getPostalCode()).isEqualTo("SW1A 0AA")`. This verbosity not only clutters your test suite but also increases the risk of subtle bugs creeping in during refactoring, especially when validating intricate relationships. While AssertJ's fluent API is a significant improvement, for custom logic and deeply nested structures, building custom assertions is key to maintaining clarity and robustness.

Leveraging AI, like Claude Code, can significantly accelerate the creation of these custom AssertJ assertions. By describing the desired validation in natural language, you can instruct Claude Code to generate the necessary Java code. For instance, a prompt like "Generate an AssertJ assertion for `CustomerOrder` that verifies the shipping address city is 'London' and the postal code is 'SW1A 0AA'," can yield a reusable assertion method. This approach abstracts away the repetitive code, allowing you to focus on the essential business logic being tested.

Here’s a conceptual demonstration of a generated assertion, assuming you've described your `CustomerOrder` and `ShippingAddress` domain objects to Claude Code:

```java
package com.example.test.assertions;

import com.example.domain.CustomerOrder;
import org.assertj.core.api.AbstractAssert;
import org.assertj.core.api.Assertions;

// Assume CustomerOrder and ShippingAddress are properly defined domain objects
// with getters like getShippingAddress(), getCity(), getPostalCode().

public class CustomerOrderAssert extends AbstractAssert<CustomerOrderAssert, CustomerOrder> {

    protected CustomerOrderAssert(CustomerOrder actual) {
        super(actual, CustomerOrderAssert.class);
    }

    public static CustomerOrderAssert assertThat(CustomerOrder actual) {
        return new CustomerOrderAssert(actual);
    }

    public CustomerOrderAssert hasShippingAddressInLondonSW1A0AA() {
        // The 'isNotNull()' assertion is automatically included by AssertJ's
        // AbstractAssert for basic null checks.
        String actualCity = actual.getShippingAddress().getCity();
        String actualPostalCode = actual.getShippingAddress().getPostalCode();

        if (!"London".equals(actualCity) || !"SW1A 0AA".equals(actualPostalCode)) {
            failWithMessage("Expected shipping address to be in London, SW1A 0AA, but found city '%s' and postal code '%s'",
                            actualCity, actualPostalCode);
        }
        return this;
    }
}
```
This custom assertion, `hasShippingAddressInLondonSW1A0AA()`, encapsulates the validation logic, making your tests more readable and declarative. Instead of chaining multiple `isEqualTo` calls, you simply use `assertThat(customerOrder).hasShippingAddressInLondonSW1A0AA();`.

A critical consideration is that the quality of the generated assertion is directly proportional to the clarity and specificity of your prompt. For domain objects with complex interdependencies or intricate validation rules, you must provide comprehensive details. Furthermore, while Claude Code can generate the initial structure, a senior developer will still need to understand AssertJ's assertion building principles to effectively refine, extend, or integrate the generated code into their existing test framework. This means the AI acts as a powerful accelerator, not a complete replacement for developer expertise.
