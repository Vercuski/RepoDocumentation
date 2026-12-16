# <a id="ONIONARCH_Tests_InfrastructureTests_ApplicationVersionTests"></a> Class ApplicationVersionTests

Namespace: [ONIONARCH.Tests.InfrastructureTests](ONIONARCH.Tests.InfrastructureTests.md)  
Assembly: ONIONARCH.Tests.dll  

Unit tests for [ApplicationVersion](ONIONARCH.Infrastructure.Versioning.ApplicationVersion.md).

```csharp
[TestFixture]
public class ApplicationVersionTests
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[ApplicationVersionTests](ONIONARCH.Tests.InfrastructureTests.ApplicationVersionTests.md)

#### Inherited Members

[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode), 
[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.MemberwiseClone\(\)](https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring)

## Methods

### <a id="ONIONARCH_Tests_InfrastructureTests_ApplicationVersionTests_Current_Should_MatchStampedInformationalVersion_AndBeValidSemVer"></a> Current\_Should\_MatchStampedInformationalVersion\_AndBeValidSemVer\(\)

Verifies that [ApplicationVersion.Current](ONIONARCH.Infrastructure.Versioning.ApplicationVersion.md#ONIONARCH_Infrastructure_Versioning_ApplicationVersion_Current) reflects the version MinVer stamped on
the build, and that it is a valid SemVer 2.0 version.

```csharp
[Test]
public void Current_Should_MatchStampedInformationalVersion_AndBeValidSemVer()
```

### <a id="ONIONARCH_Tests_InfrastructureTests_ApplicationVersionTests_FromInformationalVersion_Should_DetectPreRelease"></a> FromInformationalVersion\_Should\_DetectPreRelease\(\)

Verifies that a MinVer height-based pre-release version is recognized as a pre-release.

```csharp
[Test]
public void FromInformationalVersion_Should_DetectPreRelease()
```

### <a id="ONIONARCH_Tests_InfrastructureTests_ApplicationVersionTests_FromInformationalVersion_Should_HandleVersionWithoutBuildMetadata"></a> FromInformationalVersion\_Should\_HandleVersionWithoutBuildMetadata\(\)

Verifies that a version without build metadata is returned unchanged.

```csharp
[Test]
public void FromInformationalVersion_Should_HandleVersionWithoutBuildMetadata()
```

### <a id="ONIONARCH_Tests_InfrastructureTests_ApplicationVersionTests_FromInformationalVersion_Should_SplitBuildMetadata_FromReleaseVersion"></a> FromInformationalVersion\_Should\_SplitBuildMetadata\_FromReleaseVersion\(\)

Verifies that build metadata is split off a release version.

```csharp
[Test]
public void FromInformationalVersion_Should_SplitBuildMetadata_FromReleaseVersion()
```

### <a id="ONIONARCH_Tests_InfrastructureTests_ApplicationVersionTests_FromInformationalVersion_Should_Throw_WhenEmpty"></a> FromInformationalVersion\_Should\_Throw\_WhenEmpty\(\)

Verifies that an empty version string is rejected.

```csharp
[Test]
public void FromInformationalVersion_Should_Throw_WhenEmpty()
```

