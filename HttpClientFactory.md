## The HttpClientFactory

**What:** using a Factory to get an instance of an `HttpClient` but setup with all the magical tweaks to make it unit testable. Also, when constructor injection is not available.

**Why:** Simplify your code and make it more readable and therefore manageable. Enables unit testing of your service.   

**How:** Here's a simplistic example of downloading some data and the converting the json content to a `Foo` instance.  
NOTE: error handling, etc has been omitted for brevity.

```C#

public class MyService : IMyService
{
    public const string SomeKey = "pewpew";
 
    public async Task<Foo> GetFooAsync()
    {
        var requestUrl = "http://www.someWebsite.com/some/api?a=1&b=2";
        
        string content;
        using (var httpClient = HttpClientFactory.GetHttpClient(SomeKey))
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
    var service = new SomeService();

    // 1. Fake response.  
    // eg. responseData could be some json.
    var messageResponse = FakeHttpMessageHandler.GetStringHttpResponseMessage(responseData);  

    // 2. Fake handler that says: for this Url, return this (fake) response.  
    var messageHandler = new FakeHttpMessageHandler(requestUrl, messageResponse);
    
    // 3. Add this message handler to the factory, for the specific key.
    HttpClientFactory.AddMessageHandler(messageHandler, MyService.SomeKey);

    // Act.
    var foo = await service.GetFooAsync();
    
    // Assert.
    foo.SomeProperty.ShouldBe("something");
}

```