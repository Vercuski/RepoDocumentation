# <a id="ONIONARCH_Tests_PresentationTests_Web"></a> Namespace ONIONARCH.Tests.PresentationTests.Web

### Classes

 [ComponentTests](ONIONARCH.Tests.PresentationTests.Web.ComponentTests.md)

bUnit tests for the Web host's Razor components, rendered in-process so their code-behind
(event handlers, initialization) runs without a browser.

 [ServiceDefaultsTests](ONIONARCH.Tests.PresentationTests.Web.ServiceDefaultsTests.md)

Boots the real ONIONARCH.Presentation.Web host in memory and verifies that it uses the Aspire service
defaults. Neither test touches the database.

 [WebHostIntegrationTests](ONIONARCH.Tests.PresentationTests.Web.WebHostIntegrationTests.md)

Boots the real ONIONARCH.Presentation.Web host in memory and requests its pages, verifying the
Program.cs wiring end to end: the layers register, the middleware pipeline runs, and the Razor
components prerender. No page touches the database, so no database server is needed.

