## Faking an Http response status

**What:** A response was received but it was not an HTTP 200 OK.

**Why:** There's plenty of reasons why the response might be any number of HTTP Status codes, which are *not* `HTTP 200 OK`. Eg. An `HTTP 500 SERVER ERROR` or an Authentication problem which returns an `HTTP 401 UNAUTHORISED ERROR`, etc. An example why you should unit test for this is because imagine you require access to a locked down endpoint and your access token has expired, you might need to handle refreshing the access token and then re-attempting that data endpoint once more.

**How:** When we create the message handler, we set the HTTP Status we want to return.


```C#

public class MyService : IMyService
{
    private readonly FakeHttpMessageHandler _messageHandler;

    public MyService(FakeHttpMessageHandler messageHandler = null)
    {
        _messageHandler = messageHandler;
    }

    public async Task<Foo> GetSomeDataAsync()
    {
        HttpResponseMessage message;
        string content;
        using (var httpClient = _messageHandler == null
                   ? HttpClientFactory.GetHttpClient("someKey")
                   : HttpClientFactory.GetHttpClient(_messageHandler))
        {
            message = await httpClient.GetAsync("http://www.something.com/some/website");
            content = await message.Content.ReadAsStringAsync();
        }
        
        if (message.StatusCode != HttpStatusCode.OK)
        { 
            throw new Exception(string.Format("Drats! HttpStatusCode: {0}", message.StatusCode))
        }
        
        // Assumption: content is in a json format.
        var foo = JsonConvert.DeserializeObject<Foo>(content);
        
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
    
    // 1. Fake response.  
    var messageResponse = 
        FakeHttpMessageHandler.GetStringHttpResponseMessage(responseData, HttpStatusCode.Unauthorized);  

    // 2. Fake handler that says: for this Url, return this (fake) response.  
    var messageHandler = new FakeHttpMessageHandler(requestUrl, messageResponse);
    
    var myService = new MyService();

    // Act.
    // NOTE: network traffic will not leave your computer because you've faked the response, above.
    var exception = Should.Throw<Exception>(async () => await myService.GetSomeDataAsync());
    
    // Assert.
    result.Message.ShouldBe("Drats! HttpStatusCode: 401");
}
```