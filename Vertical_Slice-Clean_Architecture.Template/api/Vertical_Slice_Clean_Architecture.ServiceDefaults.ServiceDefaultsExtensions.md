# <a id="Vertical_Slice_Clean_Architecture_ServiceDefaults_ServiceDefaultsExtensions"></a> Class ServiceDefaultsExtensions

Namespace: [Vertical\_Slice\_Clean\_Architecture.ServiceDefaults](Vertical\_Slice\_Clean\_Architecture.ServiceDefaults.md)  
Assembly: Vertical\-Slice\_Clean\-Architecture.ServiceDefaults.dll  

Aspire service defaults shared by every host: OpenTelemetry logs, metrics and traces, and service
discovery and resilience for outgoing HTTP calls.

```csharp
public static class ServiceDefaultsExtensions
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ServiceDefaultsExtensions](Vertical\_Slice\_Clean\_Architecture.ServiceDefaults.ServiceDefaultsExtensions.md)

#### Inherited Members

[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode), 
[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring)

## Remarks

Health endpoints are not mapped here: the Infrastructure layer already maps <code>/health</code> and
<code>/health/live</code> (see <code>AddInfrastructureApplicationRegistration()</code>).

## Methods

### <a id="Vertical_Slice_Clean_Architecture_ServiceDefaults_ServiceDefaultsExtensions_AddServiceDefaults_Microsoft_Extensions_Hosting_IHostApplicationBuilder_"></a> AddServiceDefaults\(IHostApplicationBuilder\)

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

