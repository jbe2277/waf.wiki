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

- Create a public static `Log` class per assembly
  - It must be `public` so that an application can configure the TraceSource. The configuration includes defining Listeners (e.g. File, Console) and the minimum log level (Switch).
  - .NET Framework apps can use `App.config` files to configure TraceSources. .NET Core does not support this approach anymore.
- Provide a `Default` TraceSource instance
  - Optional: Add more static instances if more selective log configuration is needed.

#### Extract from [Log.cs](https://github.com/jbe2277/LoggingSample/blob/master/LoggingSample/SampleLibrary/Logging/Log.cs):
``` C#
using System.Diagnostics;

namespace SampleLibrary.Logging
{
    public static class Log
    {
        public static TraceSource Default { get; } = new TraceSource("SampleLibrary");
    }
}
```