---
layout: post
title: "Implement Large Data Exports with ASP.NET Core Streaming"
date: 2026-12-15
type: how-to
summary: "Easily implement efficient, large data exports in ASP.NET Core by having Claude Code generate response streaming logic."
image: "/claude-daily-tips/assets/images/dotnet-2026-12-15-implement-large-data-exports-with-asp-net-core-str.jpg"
tags:
  - dotnet
  - csharp
  - claude-code
  - productivity
  - devtools
---



![Implement Large Data Exports with ASP.NET Core Streaming](/claude-daily-tips/assets/images/dotnet-2026-12-15-implement-large-data-exports-with-asp-net-core-str.jpg)



When building APIs in ASP.NET Core that need to export large datasets, directly returning all data in a single HTTP response can lead to significant memory consumption and slow performance. This is particularly problematic for endpoints generating reports or bulk data downloads. The traditional approach of fetching all data into memory before serializing and sending it can quickly overwhelm the server, especially under load. A more robust pattern involves streaming the data as it becomes available, rather than waiting for the entire dataset to be materialized. This asynchronous approach allows the server to process and send data in smaller chunks, significantly reducing the peak memory footprint and improving responsiveness.

The core of this streaming pattern in ASP.NET Core relies on `IAsyncEnumerable<T>` and leveraging the `HttpResponse.BodyWriter` for efficient, asynchronous writing. By iterating over an `IAsyncEnumerable`, you can serialize each item and write it to the response stream immediately. This bypasses the need to load the entire collection into memory, making it ideal for scenarios like exporting thousands of `Product` records to CSV. The `BodyWriter`'s `WriteAsync` method is designed for this purpose, enabling you to send data in segments as it's ready. This fundamentally changes the data flow from a "load all, then send" to a "send as you go" model, dramatically improving scalability.

A common "gotcha" when implementing streaming data exports is error handling, especially after the response headers have been sent. If an exception occurs during data generation or writing at this stage, it becomes difficult to gracefully inform the client of the failure. The connection might simply terminate, leaving the client with incomplete data and no clear indication of what went wrong. Robust error handling, often involving `try-catch` blocks that wrap the streaming logic, is crucial. These blocks should aim to gracefully close the response stream, perhaps by writing an error message to the stream if possible, or at least logging the error on the server.

To illustrate, consider an ASP.NET Core controller action designed to stream a large collection of strings as plain text, with each string on a new line. You would define a method returning `Task` and use `await foreach` to iterate over an `IAsyncEnumerable<string>`. Inside the loop, each string would be serialized (in this case, simply appended with a newline character) and then asynchronously written to `Response.BodyWriter.WriteAsync`. This direct write operation ensures that data is sent to the client as soon as it's processed, minimizing server memory usage.

```csharp
using Microsoft.AspNetCore.Mvc;
using Microsoft.AspNetCore.Http.Features;
using System.Text;

[ApiController]
[Route("[controller]")]
public class StreamController : ControllerBase
{
    [HttpGet("stream-text")]
    public async Task StreamTextAsync()
    {
        // Simulate a large asynchronous enumerable of strings
        IAsyncEnumerable<string> data = GenerateLargeStringData();

        // Set content type for plain text
        Response.ContentType = "text/plain";
        Response.StatusCode = 200; // Explicitly set status code

        var writer = Response.BodyWriter;
        var utf8 = Encoding.UTF8;

        try
        {
            await foreach (var line in data)
            {
                // Write the string followed by a newline
                await writer.WriteAsync(utf8.GetBytes(line));
                await writer.WriteAsync(utf8.GetBytes(Environment.NewLine));
            }
        }
        catch (Exception ex)
        {
            // Log the exception here for server-side monitoring
            Console.WriteLine($"Error during streaming: {ex.Message}");

            // Attempt to write an error message if possible, though challenging after headers are sent
            // A more robust solution might involve a wrapper response or a different error signaling mechanism.
            // For simplicity, we just log and let the connection likely break.
            // If headers aren't sent, you could set Response.StatusCode and write an error message.
            // In this example, we assume headers might have been sent.
            // Consider adding a specific error response structure if your API contract allows.
        }
        finally
        {
            // Ensure the stream is flushed and closed
            await writer.FlushAsync();
        }
    }

    // Helper method to simulate large data generation
    private async IAsyncEnumerable<string> GenerateLargeStringData()
    {
        for (int i = 1; i <= 10000; i++) // Simulate 10,000 items
        {
            yield return $"This is line number {i}";
            // Simulate some async work
            await Task.Delay(1);
        }
    }
}
```
