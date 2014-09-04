## Faking an exception

**What:** Throwing an exception when the HttpClient attempts to retrieve some data.

**Why:** Sometimes a severe network error might occur and an exception could be thrown. This is how you can test for that scenario.

**How:** Create a fake message handler that will throw an exception.

NOTE: I'm leveraging the `HttpClientFactory` which is part of this library.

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
    const string errorMessage = "Oh man - something bad happened.";
    var exception = new HttpRequestException(errorMessage);
    HttpClientFactory.MessageHandler = new FakeHttpMessageHandler(exception);
    
    // Act.
    // NOTE: network traffic will not leave your computer because you've faked the response, above.
    var exception = Should.Throw<HttpRequestException>(async () => await myService.GetSomeDataAsync());
    
    // Assert.
    exception.Message.ShouldBe(errorMessage);
}
```