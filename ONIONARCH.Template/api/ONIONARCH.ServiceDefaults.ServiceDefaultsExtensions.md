# <a id="ONIONARCH_ServiceDefaults_ServiceDefaultsExtensions"></a> Class ServiceDefaultsExtensions

Namespace: [ONIONARCH.ServiceDefaults](ONIONARCH.ServiceDefaults.md)  
Assembly: ONIONARCH.ServiceDefaults.dll  

Aspire service defaults shared by every host: OpenTelemetry logs, metrics and traces, and service
discovery and resilience for outgoing HTTP calls.

```csharp
public static class ServiceDefaultsExtensions
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ServiceDefaultsExtensions](ONIONARCH.ServiceDefaults.ServiceDefaultsExtensions.md)

#### Inherited Members

[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode), 
[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring)

## Remarks

The Infrastructure layer already maps <code>/health</code>, so only <code>/alive</code> is added here.

## Methods

### <a id="ONIONARCH_ServiceDefaults_ServiceDefaultsExtensions_AddServiceDefaults_Microsoft_Extensions_Hosting_IHostApplicationBuilder_"></a> AddServiceDefaults\(IHostApplicationBuilder\)

Adds the service defaults to a host.

```csharp
public static IHostApplicationBuilder AddServiceDefaults(this IHostApplicationBuilder builder)
```

#### Parameters

`builder` [IHostApplicationBuilder](https://learn.microsoft.com/dotnet/api/microsoft.extensions.hosting.ihostapplicationbuilder)

The host builder to register services with.

#### Returns

 [IHostApplicationBuilder](https://learn.microsoft.com/dotnet/api/microsoft.extensions.hosting.ihostapplicationbuilder)

The same <code class="paramref">builder</code>, for chaining.

#### Remarks

Call this after <code>AddInfrastructureRegistration()</code>, which clears the logging providers
registered before it and would remove the OpenTelemetry one.

### <a id="ONIONARCH_ServiceDefaults_ServiceDefaultsExtensions_MapAliveEndpoint_Microsoft_AspNetCore_Builder_WebApplication_"></a> MapAliveEndpoint\(WebApplication\)

Maps <code>/alive</code>, which runs no checks, so it answers <code>200</code> whenever the process can serve
requests. Use it for liveness probes: a failing dependency must not get the host restarted.

```csharp
public static WebApplication MapAliveEndpoint(this WebApplication app)
```

#### Parameters

`app` [WebApplication](https://learn.microsoft.com/dotnet/api/microsoft.aspnetcore.builder.webapplication)

The web application to configure.

#### Returns

 [WebApplication](https://learn.microsoft.com/dotnet/api/microsoft.aspnetcore.builder.webapplication)

The same <code class="paramref">app</code>, for chaining.

