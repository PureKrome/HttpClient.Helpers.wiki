## Constructor Injection

**What:** inject an instance of a `FakeHttpMessageHandler` into the service/method which the Factory uses to return a special mocked `HttpClient` instance. Also, a Factory + Key method is available when you cannot use constructor injection.

**Why:** Simplify your code and make it more readable and therefore manageable. Enables unit testing of your service.   

**How:** Here's a simplistic example of downloading some data and the converting the json content to a `Foo` instance.  
NOTE: error handling, etc has been omitted for brevity.

```C#

public class MyService : IMyService
{
    private readonly FakeHttpMessageHandler _messageHandler;
    
    public MyService(FakeHttpMessageHandler messageHandler = null)
    {
        _messageHandler = messageHandler;
    }
    
    public async Task<Foo> GetFooAsync()
    {
        var requestUrl = "http://www.someWebsite.com/some/api?a=1&b=2";
        
        string content;
        using (var httpClient = messageHandler == null 
            ? HttpClientFactory.GetHttpClient()
            : HttpClientFactory.GetHttpClient(_messageHandler);
        {
            // Grab all the client
            content = await httpClient.GetContentAsync();
        }
    
        // Convert json content into a Foo.
        var foo = JsonConvert.DeserializeObject<Foo>(content);
        return foo;
    }
}
```

.. and this is how a unit test now looks :)

```C#

[Fact]
public async Task GivenAValidRequestUrl_GetFooAsync_ReturnsAFoo()
{
    // Arrange.
    // 1. Fake response.  
    // eg. responseData could be some json.
    var messageResponse = FakeHttpMessageHandler.GetStringHttpResponseMessage(responseData);  

    // 2. Fake handler that says: for this Url, return this (fake) response.  
    var messageHandler = new FakeHttpMessageHandler(requestUrl, messageResponse);
    
    // 3. Manually inject the messageHandler.
    //    NOTE: This would _really_ be handled via DI/IoC. 
    var service = new SomeService(messageHandler);

    // Act.
    var foo = await service.GetFooAsync();
    
    // Assert.
    foo.SomeProperty.ShouldBe("something");
}

```