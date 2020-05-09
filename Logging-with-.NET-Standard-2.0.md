### Introduction
- Various loggers exist for .NET. Examples:
  - [Microsoft.Extensions.Logging](https://docs.microsoft.com/en-us/aspnet/core/fundamentals/logging) (Designed for ASP .NET)
  - [NLog](https://nlog-project.org)
  - [Serilog](https://serilog.net)
- Application decides which one to use.
- But which one to use for a re-usable library?

### Logging in re-usable .NET Standard 2.0 libraries
- [Microsoft.Extensions.Logging.Abstractions](https://docs.microsoft.com/en-us/dotnet/api/microsoft.extensions.logging.abstractions)
  - Adapters exists for common .NET logging implementations
  - Requires an additional dependency to a NuGet package
- [TraceSource](https://docs.microsoft.com/en-us/dotnet/api/system.diagnostics.tracesource)
  - No dependency needed

### TraceSource
This chapter contains some guidelines how the TraceSource might be used for logging.

https://github.com/jbe2277/LoggingSample/blob/946cd76a9ca1608e52d4379e019fed4add2fde16/LoggingSample/SampleLibrary/Logging/Log.cs