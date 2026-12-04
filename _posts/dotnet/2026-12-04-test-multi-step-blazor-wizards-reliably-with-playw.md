---
layout: post
title: "Test Multi-Step Blazor Wizards Reliably with Playwright"
date: 2026-12-04
type: how-to
summary: "Ensure your multi-step Blazor wizards function correctly end-to-end using Playwright and Claude Code for test generation."
image: "/claude-daily-tips/assets/images/dotnet-2026-12-04-test-multi-step-blazor-wizards-reliably-with-playw.jpg"
tags:
  - dotnet
  - csharp
  - claude-code
  - automation
  - devtools
---



![Test Multi-Step Blazor Wizards Reliably with Playwright](/claude-daily-tips/assets/images/dotnet-2026-12-04-test-multi-step-blazor-wizards-reliably-with-playw.jpg)



Testing multi-step wizard components in Blazor applications can be a significant hurdle for .NET developers. Manually verifying each stage, from data entry to state transitions, is not only time-consuming but also a breeding ground for subtle bugs. Playwright, with its robust end-to-end testing capabilities, provides a powerful solution, and leveraging AI assistance can dramatically streamline the creation of these intricate test suites.

To get started with Playwright in your .NET project, ensure you’ve installed the necessary packages: `dotnet add package Microsoft.Playwright.NUnit` for the test adapter. Then, install the browser binaries globally with `dotnet tool install Microsoft.Playwright.CLI --global` followed by `playwright install`. Once your environment is set up, you can use AI to generate the foundational test structure. For a typical three-step wizard (e.g., User Details, Address, Confirmation), describe this flow to an AI tool, requesting a Playwright test in C# that simulates user interaction through each step.

Here's a conceptual example of what an AI-assisted Playwright test might produce, demonstrating navigation and assertions through a wizard:

```csharp
using Microsoft.Playwright;
using NUnit.Framework;
using System.Threading.Tasks;

namespace BlazorWizardTests;

[Parallelizable(ParallelScope.Self)]
[TestFixture]
public class WizardTests
{
    [Test]
    public async Task CompleteUserAddressWizardFlow()
    {
        using var playwright = await Playwright.CreateAsync();
        // Launching with Headless = false can be helpful for debugging
        await using var browser = await playwright.Chromium.LaunchAsync(new BrowserTypeLaunchOptions { Headless = true });
        var context = await browser.NewContextAsync();
        var page = await context.NewPageAsync();

        // Navigate to the wizard's starting page.
        await page.GotoAsync("http://localhost:5000/wizard"); // Adjust URL as needed

        // Step 1: Populate User Details and proceed.
        await page.Locator("input[name='FirstName']").FillAsync("John");
        await page.Locator("input[name='LastName']").FillAsync("Doe");
        await page.Locator("button:has-text('Next')").ClickAsync();
        // Crucially, wait for the UI to update or navigate to the next step.
        await page.WaitForNavigationAsync(); // Or WaitForSelectorAsync for specific elements

        // Step 2: Enter Address information.
        await page.Locator("input[name='Street']").FillAsync("123 Main St");
        await page.Locator("input[name='City']").FillAsync("Anytown");
        await page.Locator("button:has-text('Next')").ClickAsync();
        await page.WaitForNavigationAsync();

        // Step 3: Verify content on the confirmation page.
        await page.WaitForSelectorAsync("text='Review your details'");
        Assert.IsTrue(await page.Locator("text='John Doe'").IsVisibleAsync(), "User's full name not displayed.");
        Assert.IsTrue(await page.Locator("text='123 Main St, Anytown'").IsVisibleAsync(), "Address details not displayed.");
        await page.Locator("button:has-text('Submit')").ClickAsync();
        await page.WaitForNavigationAsync();

        // Assert the final success state.
        await page.WaitForSelectorAsync("text='Wizard completed successfully!'");
    }
}
```

A common pitfall when testing multi-step Blazor components is managing the asynchronous nature of component updates. Simply clicking a button might not guarantee that the subsequent UI elements are rendered and ready. Playwright's powerful waiting mechanisms, such as `WaitForNavigationAsync`, `WaitForSelectorAsync`, and implicitly through actions like `ClickAsync` which often wait for elements to be visible, are essential. Relying solely on `Thread.Sleep` is an anti-pattern; instead, use these explicit waits to ensure your Blazor component has processed user interactions and updated the DOM before proceeding with further assertions or actions.

To practice this, add the `Microsoft.Playwright.NUnit` NuGet package to your Blazor project. Start by writing a simple test that navigates to a page and clicks a button, observing how Playwright waits for elements to become interactive. This hands-on approach will solidify your understanding of the setup and the importance of asynchronous handling in reliable end-to-end testing.
