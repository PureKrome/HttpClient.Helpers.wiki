## Single endpoint

**What:** faking a single request endpoint

**Why:** unit testing a service that makes a request to one endpoint.

**How:** Create a fake response for the single endpoint.  
*NOTE: we use the HttpClientFactory so we can easily unit test this service*

```C#

public class MyService : IMyService
{
    public async Task<Foo> GetSomeDataAsync()
    {
        HttpResponseMessage message;
        string content;
        using (var httpClient = HttpClientFactory.GetHttpClient())
        {
            message = await httpClient.GetAsync("http://www.something.com/some/website");
            content = await message.Content.ReadAsStringAsync();
        }
        
        if (message.StatusCode != HttpStatusCode.OK)
        { 
            // TODO: handle this ru-roh-error.
        }
        
        // Assumption: content is in a json format.
        var foo = JsonConvert.Deserialize<Foo>(content);
        
        return foo;
    }
}

// ... and a unit test ...

[Fact]
public async Task GivenAValidHttpRequest_GetSomeDataAsync_ReturnsAFoo()
{
    // Arrange.
    const string requestUrl = "http://www.something.com/some/website";  
    const string responseData = "I am not some Html.";
    var myService = new MyService();

    // 1. Fake response.  
    var messageResponse = FakeHttpMessageHandler.GetStringHttpResponseMessage(responseData);  

    // 2. Fake handler that says: for this Url, return this (fake) response.  
    HttpClientFactory.MessageHandler = new FakeHttpMessageHandler(requestUrl, messageResponse);
    
    // Act.
    // NOTE: network traffic will not leave your computer because you've faked the response, above.
    var result = myService.GetSomeDataAsync();
    
    // Assert.
    result.Id.ShouldBe(69);
}
```