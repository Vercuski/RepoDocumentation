# <a id="ONIONARCH_Tests_PresentationTests_Api"></a> Namespace ONIONARCH.Tests.PresentationTests.Api

### Classes

 [ResultExtensionsTests](ONIONARCH.Tests.PresentationTests.Api.ResultExtensionsTests.md)

Unit tests for [ResultExtensions](ONIONARCH.Presentation.API.Extensions.ResultExtensions.md), the single mapping from [Result<T\>](ONIONARCH.Application.Abstractions.Result-1.md) to an
HTTP response used by every controller action.

 [SampleControllerTests](ONIONARCH.Tests.PresentationTests.Api.SampleControllerTests.md)

Unit tests for [SampleController](ONIONARCH.Presentation.API.Controllers.SampleController.md): each action must build the right request from its
input, dispatch it through [ISender](ONIONARCH.Application.Abstractions.ISender.md), and map the result to the right HTTP response.

 [ServiceDefaultsTests](ONIONARCH.Tests.PresentationTests.Api.ServiceDefaultsTests.md)

Boots the real ONIONARCH.Presentation.API host in memory and verifies that it uses the Aspire service
defaults. Neither test touches the database.

