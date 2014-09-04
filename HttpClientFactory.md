## The HttpClientFactory

**What:** this is the main way to get an instance of an `HttpClient` but setup with all the magical tweaks to make it unit testable. 

**Why:** Simplify your code and make it more readable and therefore manable. Enables unit testing of your service.   

**How:** Here's a simplistic example of downloading some data and the converting the json content to a `Foo` instance.  
NOTE: error handling, etc has been omitted for brevity.

```C#

public class MyService : IMyService
{
    public async Task<Foo> GetFooAsync()
    {
        var requestUrl = "http://www.someWebsite.com/some/api?a=1&b=2";
    
        string content;
        using (var httpClient = HttpClientFactory.GetHttpClient())
        {
            // Grab all the client
            content = await httpClient.GetContentAsync();
        }
    
        // Convert json content into a Foo.
        var foo = JsonConvert.Deserialize<Foo>(content);
    
        return foo;
    }
}
```

So why is this the recommened way to utilize this library?  
Well, when you trying to unit test that service, this is all you need to do..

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
    // NOTE: Notice how we've set our custom fake message handler to the -factory-
    //       this means, when ever someone retrieves an HttpClient instance from the
    //       factory, it will be initialized with this message handler.
    HttpClientFactory.MessageHandler = new FakeHttpMessageHandler(requestUrl, messageResponse);

    // Act.
    var foo = await service.GetFooAsync();
    
    // Assert.
    foo.SomeProperty.ShouldBe("something");
}

```