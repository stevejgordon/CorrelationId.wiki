Provides basic middleware for syncing a TraceIdentity (correlation ID) across ASP.NET Core APIs.

# Installation

First install the package via NuGet: Install-Package CorrelationId

## v2.x

In order to use the 2.0.0 version of this library, the IServiceCollection extension method will need to be called in ConfigureServices:

```
public void ConfigureServices(IServiceCollection services)
{
   services.AddMvc();
   services.AddCorrelationId();
}
```

The middleware then needs to be added in the Configure method, prior to registering calling UseMvc and any other middleware that you want to have access to the correct CorrelationId. Usually it can be one of the first items registered.

```
public void Configure(IApplicationBuilder app, IHostingEnvironment env)
{
   app.UseCorrelationId();

   if (env.IsDevelopment())
   {
	  app.UseDeveloperExceptionPage();
   }

   app.UseMvc();
}
```

## v1.x (Depreciated)
To enable the middleware, add the following line to your Configure method (usually located in Startup.cs).

    app.UseCorrelationId();

This needs to be included at the top of your Configure method to ensure that this is registered first in the pipeline. Otherwise you may have some log messages using the prior TraceIdentifier.

Any calls your application passing a CorrelationID header will then result in the TraceIdentifier being updated to match the provided ID.

By default CorrelationId looks for a header named "X-Correlation-ID". This is configurable (see below).

Once registered, all default MVC logging will use the updated TraceIdenfier.

You can access the HttpContext.TraceIdentifier if you wish to access the CorrelationId for custom logging. This depends on having access to the HttpContext which may not always be the case. By default in MVC you have access to the context on a Controller.

If you need access in a custom class you may need to include the IHttpContextAccessor in your constructor. This will work assuming this has been added to the service provider. By default, MVC no longer adds this (see [this issue](https://github.com/aspnet/Hosting/issues/793)), but you may register it yourself. If you are using ASP.NET Core Identity, then that will already have included the service registration.

### Passing on the correlation ID

When your code calls another service you will need to get the correlation ID from the HttpContext.TraceIdentifier property and pass it as a header in your HTTP call. As long as both services are configured with the same header name and both have the Correlation ID middleware enabled, you will see all logging using a matching value.

### Configuration

If you want to customise the header name which is inspected for an existing CorrelationId then you may register the middleware, passing in a CorrelationIdOptions. There are two options you may set:

1. Header - This is the name of the header to inspect for an existing CorrelationId.
2. IncludeInResponse - Determines whether the CorrelationId is included in HttpResponses to the client.

**Example of registration with options:**

    app.UseCorrelationId(new CorrelationIdOptions {
        Header = "a-different-header"
    });