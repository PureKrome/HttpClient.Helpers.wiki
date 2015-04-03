## Wildcard enpoints

**What:** faking either a single or multiple requests but it is for any request endpoint.

**Why:** you're don't care about the endpoint OR it might be different each time. Or you're being slack :)

**How:** Create a fake response but don't define the request endpoint *or* use an `asterix` for the request endpoint.

*NOTE: Once again, using constructor injection in this sample, but the Factory + Key is perfectly suitable.*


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
        var foo = await GetSomeFooDataAsync();
        foo.Baa = await GetSomeBaaDataAsync();
        
        return foo;
    }

    private async Task<Foo> GetSomeFooDataAsync()
    {
        HttpResponseMessage message;
        string content;
        using (var httpClient = _messageHandler == null
                  ? HttpClientFactory.GetHttpClient("someKey)
                  : HttpClientFactory.GetHttpClient(_messageHandler))
        {
            message = await httpClient.GetAsync("http://www.something.com/some/website");
            content = await message.Content.ReadAsStringAsync();
        }
        
        if (message.StatusCode != HttpStatusCode.OK)
        { 
            // TODO: handle this ru-roh-error.
        }
        
        // Assumption: content is in a json format.
        return JsonConvert.Deserialize<Foo>(content);
    }
    
    private async Task<Baa> GetSomeBaaDataAsync()
    {
        HttpResponseMessage message;
        string content;
        using (var httpClient = _messageHandler == null
                  ? HttpClientFactory.GetHttpClient("someKey)
                  : HttpClientFactory.GetHttpClient(_messageHandler))
        {
            // NOTE: notice how this request endpoint is different to the one, above?
            message = await httpClient.GetAsync("http://www.something.com/another/site");
            content = await message.Content.ReadAsStringAsync();
        }
        
        if (message.StatusCode != HttpStatusCode.OK)
        { 
            // TODO: handle this ru-roh-error.
        }
        
        // Assumption: content is in a json format.
        return JsonConvert.Deserialize<Baa>(content);
    }
}

// ... and a unit test ...


[Fact]
public async Task GivenSomeValidHttpRequests_GetSomeDataAsync_ReturnsAFoo()
{
    // Arrange.
    const string requestUrl1 = "http://www.something.com/some/website";
    const string responseData1 = "I am not some Html.";
    
    // 1. First fake response.
    var messageResponse1 = FakeHttpMessageHandler.GetStringHttpResponseMessage(responseData1);

    // NOTE: notice how this request url is an asterix? This means that this is a catchall
    //       for any endpoint. If the httpClient isn't attempted the request url above,
    //       then it will use this response instead.
    const string requestUrl2 = "*";
    const string responseData2 = "Html, I am not.";
    
    // 2. Second fake response.
    var messageResponse2 = FakeHttpMessageHandler.GetStringHttpResponseMessage(responseData2);

    var messageResponses = new Dictionary<string, HttpResponseMessage>
    {
        {requestUrl1, messageResponse1},
        {requestUrl2, messageResponse2}
    };

    // 3. Wire up the Factory to return these fake responses if those urls are attempted.
    var messageHandler = new FakeHttpMessageHandler(messageResponses);

    var myService = new MyService(messageHandler);

    // Act.
    // NOTE: network traffic will not leave your computer because you've faked the response, above.
    var result = myService.GetSomeDataAsync();
    
    // Assert.
    result.Id.ShouldBe(69);
}
```

---

### Pro Tip!

It's also possible to just use a wildcard with a single route endpoint.  
This is basically saying: *I don't care where I'm going, just return this response data*.

```C#
    // 1. Fake response.  
    var messageResponse = FakeHttpMessageHandler.GetStringHttpResponseMessage(responseData);  

    // 2. Fake handler that says: for any Url, return this (fake) response.  
    var messageHandler = new FakeHttpMessageHandler(messageResponse);
    
```