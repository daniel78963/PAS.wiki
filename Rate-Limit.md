The **AspNetCoreRateLimit** package (https://github.com/stefanprodan/AspNetCoreRateLimit#readme) by Stefan Prodan and Cristi Pufu.

This package contains an IpRateLimitMiddleware and a ClientRateLimitMiddleware to support the IP Address and client-key throttling strategies respectively.


**Nuget package:** 
* AspNetCoreRateLimit
* AspNetCoreRateLimit.Redis

### in the Program class:

```
 //Rate Limit
 // needed to load configuration from appsettings.json
 builder.Services.AddOptions();
 // needed to store rate limit counters and ip rules
 builder.Services.AddMemoryCache();
 //load general configuration from appsettings.json
 builder.Services.Configure<IpRateLimitOptions>(builder.Configuration.GetSection("IpRateLimiting"));
 // inject counter and rules stores
 builder.Services.AddSingleton<IIpPolicyStore, MemoryCacheIpPolicyStore>();
 builder.Services.AddSingleton<IRateLimitCounterStore, MemoryCacheRateLimitCounterStore>();
 // Add framework services.
 builder.Services.AddInMemoryRateLimiting();
 // configure the resolvers
 builder.Services.AddSingleton<IRateLimitConfiguration, RateLimitConfiguration>();
 // https://github.com/aspnet/Hosting/issues/793
 // the IHttpContextAccessor service is not registered by default.
 // the clientId/clientIp resolvers use it.
 builder.Services.AddSingleton<IHttpContextAccessor, HttpContextAccessor>();
 // configuration (resolvers, counter key builders)
 builder.Services.AddSingleton<IRateLimitConfiguration, RateLimitConfiguration>();
```

### in appsettings.json file:

``` 
,
  "IpRateLimiting": {
    "EnableEndpointRateLimiting": true,
    "StackBlockedRequests": false,
    "RealIPHeader": "X-Real-IP",
    "ClientIdHeader": "X-ClientId",
    "HttpStatusCode": 429,
    "QuotaExceededResponse": {
      "Content": "{{\"error\":{{\"code\": 1429, \"message\":\"Request bloqued. API calls quota exceeded!\"}}}}",
      "ContentType":  "application/json"
    },
    "GeneralRules": [
      {
        "Endpoint": "GET:/products",
        "Period": "5s",
        "Limit": 2
      },
      {
        "Endpoint": "*",
        "Period": "1m",
        "Limit": 20
      }
    ]
  }
```


***
If **EnableEndpointRateLimiting** is set to **false** then the limits will apply globally and only rules that have as endpoint * will apply. For example if you set a limit of 5 calls per second, any HTTP call to any endpoint will count towards that limit.

If **EnableEndpointRateLimiting** is set to **true** then the limits will apply for each endpoint as in {HTTP_Verb}{PATH}. For example if you set a limit of 5 calls per second for *:/api/values a client can call GET /api/values 5 times per second but also 5 times PUT /api/values.

If **StackBlockedRequests** is set to **false** rejected calls are not added to the throttle counter. If a client makes 3 requests per second and you've set a limit of one call per second, other limits like per minute or per day counters will only record the first call, the one that wasn't blocked. If you want rejected requests to count towards the other limits, you'll have to set StackBlockedRequests to true.

The **RealIpHeader** is used to extract the client IP when your Kestrel server is behind a reverse proxy, if your proxy uses a different header then X-Real-IP use this option to set it up.

The **ClientIdHeader** is used to extract the client id for white listing, if a client id is present in this header and matches a value specified in ClientWhitelist then no rate limits are applied.

***

[CodeMaze "Rate Limiting in ASP.NET Core Web API"](https://code-maze.com/aspnetcore-web-api-rate-limiting/#:~:text=ASP.NET%20Core%20does%20not,extensibility%20options%20for%20this%20purpose)

[Rate limiting based on client IP](https://riptutorial.com/asp-net-core/example/18611/rate-limiting-based-on-client-ip)

[Stefan Prodan (repo)](https://github.com/stefanprodan/AspNetCoreRateLimit)
