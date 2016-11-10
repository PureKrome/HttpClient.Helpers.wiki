## Wildcard enpoints

**What:** faking either a single or multiple requests but it is for any request endpoint.

**Why:** you're don't care about the endpoint OR it might be different each time. Or you're being slack :)

**How:** Create a fake response but don't define the request endpoint.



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
        // This method will match an exact setup (when you check the unit tests setup below).
        var foo = await GetSomeFooDataAsync();

        // This method will match the 2nd setup because _no_ request url was set .. so that's basically
        // matching because that setup is a *wildcard* setup (i.e. ignore the request url when checking).
        foo.Baa = await GetSomeBaaDataAsync();
        
        return foo;
    }

    private async Task<Foo> GetSomeFooDataAsync()
    {
        HttpResponseMessage message;
        string content;
        using (var httpClient = _messageHandler == null
                  ? new System.Net.Http.HttpClient()
                  : new System.Net.Http.HttpClient(_messageHandler))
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
                  ? new System.Net.Http.HttpClient()
                  : new System.Net.Http.HttpClient(_messageHandler))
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

    // 1. First fake response.
    const string requestUrl1 = ;
    var responseData1 = FakeHttpMessageHandler.GetStringHttpResponseMessage(expectedContent1);
    var option1 = new HttpMessageOptions
                  {
                      HttpMethod = HttpMethod.Get,
                      RequestUri = "http://www.something.com/some/website",
                      HttpResponseMessage = "{ \"Id\":69 }"
                  };

    // 2. Second fake response.
    const string expectedContent = "{ \"Alias\":"pewpew" }";
    var responseData2 = FakeHttpMessageHandler.GetStringHttpResponseMessage(expectedContent);
    var option2 = new HttpMessageOptions
                  {
                      HttpMethod = HttpMethod.Get,
                      //RequestUri = null,   <-- commented out / omitted on purpose.
                      HttpResponseMessage = responseData2 
                  };
    
    var messageResponses = new List<HttpMessageOptions>
    {
        option1,
        option2
    };

    // 3. Wire up the Factory to return these fake responses if those urls are attempted.
    var messageHandler = new FakeHttpMessageHandler(messageResponses);

    var myService = new MyService(messageHandler);

    // Act.
    // NOTE: network traffic will not leave your computer because you've faked the response, above.
    var result = myService.GetSomeDataAsync();
    
    // Assert.
    result.Id.ShouldBe(69);
    result.Baa.Alias.ShouldBe("pewpew");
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