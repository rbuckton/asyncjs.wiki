An error raised during an http request

### Syntax ###
```ts
export interface HttpError extends Error {
  httpClient: HttpClient;
  response: HttpResponse;
}
```

### Properties ###
<dl>
  <dt>httpClient</dt>
  <dd>The [[HttpClient|HttpClient class]] that initiated the request</dd>

  <dt>httpResponse</dt>
  <dd>The [[HttpResponse|HttpResponse class]] for the error</dd>

  <dt>name (inherited from Error)</dt>
  <dd>The name of the error ("HttpError").</dd>

  <dt>message (inherited from Error)</dt>
  <dd>The message for the error</dd>
</dl>

### Requirements ###
* **Supported Platforms:** Browser
* **Module:** [[httpclient|httpclient module]]
* **Library:** httpclient.ts

### See Also ###
* [[HttpClient|HttpClient class]]
* [[HttpResponse|HttpResponse class]]