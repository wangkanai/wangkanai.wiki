## Installation

Installation of detection library is now done with a single package reference point.

```powershell
PM> install-package Wangkanai.Detection -pre
```

While it is still possible to install the individual package if you just need that specific resolver.

```powershell
PM> install-package Wangkanai.Detection.Device -pre  
PM> install-package Wangkanai.Detection.Browser -pre  
PM> install-package Wangkanai.Detection.Engine -pre   //concept
PM> install-package Wangkanai.Detection.Platform -pre //concept
PM> install-package Wangkanai.Detection.Crawler -pre  
```

## Configuration

This library host the component to resolve the access client device type.

Implement of the library into your web application is done by configuring the `Startup.cs` by adding the detection service in the `ConfigureServices` method.

```csharp
public void ConfigureServices(IServiceCollection services)
{
	// Add detection services container and device resolver service.
    services.AddDetection();

    // Add framework services.
    services.AddMvc();
}
```

* `AddDetection()` Adds the detection services to the services container.

While the detection service is configured globally, its can also be configure individually if you only need some functions.

```csharp
public void ConfigureServices(IServiceCollection services)
{
    // Add detection services container and device resolver service.
    services.AddDetectionCore()
        .AddDevice()
        .AddBrowser()
        .AddPlatform()  // concept
        .AddEngine()    // concept
        .AddCrawler();

    // Add framework services.
    services.AddMvc();
}
```

* `AddDetectionCore()` Adds the detection services to the services container.
* `AddDevice()` Adds the device resolver service to the detection core services builder.
* `AddBrowser()` Adds the browser resolver service to the detection core services builder.
* `AddPlatform()` Adds the platform resolver service to the detection core services builder.
* `AddEngine()` Adds the engine resolver service to the detection core services builder.
* `AddCrawler()` Adds the crawler resolver service to the detection core services builder.