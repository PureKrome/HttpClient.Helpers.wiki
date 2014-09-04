## Adding Credentials

**What:** adding credentials to an HttpClient

**Why:** some resources are restricted/locked down and require some form of credentials to access it.  
*Eg:* accessing an API that requires an apiKey for authentication.

**How:** Here, I've created a property which wraps the common logic, instead of having to copy/paste this everytime.

NOTE: I'm leveraging the `HttpClientFactory` which is part of this library.

```C#
// Arrange.
const string requestUrl = "http://www.something.com/some/website";
const string responseData = "I am not some Html.";
var messageResponse = FakeHttpMessageHandler.GetStringHttpResponseMessage(responseData);
HttpClientFactory.MessageHandler = new FakeHttpMessageHandler(requestUrl, messageResponse)
{
    Credentials = new NetworkCredential("apiKey", "secretKeyValue")
};
```