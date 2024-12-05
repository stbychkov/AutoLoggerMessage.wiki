We all know how important logging is in our apps and you might find plenty of logging statements in almost every project. Let's explore the evolution of logging techniques in .NET, from basic implementations to advanced ones.

## Iteration #0.

Let's take this logging statement as an example:

```csharp
logger.LogTrace("Event {EventName} has been processed in {Time} ms", eventName, time);
```

Looking closely at this logging statement, we can notice several issues:

* Redundant string allocation if the logger has been configured with a higher minimum log level than in the logging statement.
* It involves redundant boxing message parameters into an object array, causing memory-related problems.
* Potential runtime errors if a parameter is missing.
* There is limited caching of formatters to transform templates into actual log messages.

We have a quite extensive explanation of these problems in [this](https://andrewlock.net/exploring-dotnet-6-part-8-improving-logging-performance-with-source-generators/) article.

## Iteration #1.

To address these problems, Microsoft introduced the [LoggerMessage.Define<T>](https://learn.microsoft.com/en-us/dotnet/api/microsoft.extensions.logging.loggermessage.define) method, allowing you to specify custom formatting and resolve the issues mentioned earlier.

For that, you have to define it like this:

```csharp
private static readonly Action<ILogger, string, double, Exception?> _callback = 
    LoggerMessage.Define<string, double>(
        LogLevel.Trace,
        new EventId(eventId, nameof(EventProcessed)),
        "Event {EventName} has been processed in {Time} ms"
    );
```

While it resolves most issues, this code appears more suited for machines than humans. It's not easy to maintain and I can hardly imagine anyone enthusiastically replacing standard logger calls with this.

## Iteration #2.

Microsoft released `LoggerMessage` source generator that became a go-to tool for efficient logging. This source generator creates LoggerMessage.Define methods automatically based on specific method declarations. For example:

```csharp
[LoggerMessage(
    Level = LogLevel.Trace,
    Message = "Event {EventName} has been processed in {Time} ms"
)]
public partial void LogEventProcessesing(string eventName, double time);
```

So basically it generates the same code as in the previous example but in a more human-readable form. It looks okay, right?

I tried using this approach in a mid-sized project with thousands of logging statements but gave up after just four 😣. I found this approach is definitely better than **iteration #1**, but it still comes with several challenges:

* It forces you to organize your project in a specific way. Either you use a separate static class for your log message declarations, making them distant from where they're actually used, or you end up with a bunch of partial methods in the class where the logging statements are present (too much not business-related code + the class must be changed to partial as well 🫣).
* It's still a lot of boilerplate. You can easily multiply the amount of code you write by 3 for each logging statement...
* It can lead to inconsistency of how the logger is used in your project and when you see mixing approaches here and there, it doesn't look good IMHO.

![image](https://github.com/user-attachments/assets/cf825e35-72f7-42c2-95dd-2707181c157f)

## Iteration #3.

I want to revisit **iteration #0** as it offers a simpler way to write logger statements while retaining the benefits of the later iterations. How can we achieve that? 

This is where `AutoLoggerMessage` comes in. It's another source generator that works on top of the existing `LoggerMessage` source generator that does all routine work for you. You need to use your regular `ILogger.Log+` methods to write logging messages as you usually do and all source generator boilerplate will be generated without your intervention. The final result:

```csharp
logger.LogTrace("Event {EventName} has been processed in {Time} ms", eventName, time);
```

You can achieve performance boosts of up to 90% according to my benchmarks just by including this source generator in your project. 

| Configuration          | Mean      | Ratio | Allocated |
|------------------------|-----------|-------|-----------|
| Default implementation | 38.149 ns | 1.00  | 216 B     |
| Default + AutoLogger   | 3.734 ns  | 0.10  | -         |
| AutoLoggerMessage      | 3.747 ns  | 0.10  | -         |


