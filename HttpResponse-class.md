Contains the details of the response of an asynchronous HTTP request.

### Synatx ###
```js
export class HttpResponse {
  constructor(request: HttpRequest, xhr: XMLHttpRequest);
  public request: HttpRequest;
  public status: number;
  public statusText: string;
  public responseText: string;
  public responseObject: any;
  public getAllResponseHeaders(): string;
  public getResponseHeader(header: string): string;
}
```

### Constructors ###
<dl>
  <dt>new HttpResponse(HttpRequest,XMLHttpRequest)</dt>
  <dd>Creates a new HttpResponse</dd>
</dl>

### Properties ###
<dl>
  <dt>request</dt>
  <dd>Gets the request for this response</dd>

  <dt>status</dt>
  <dd>Gets the status code for the response</dd>
  
  <dt>statusText</dt>
  <dd>Gets the status text for the response</dd>

  <dt>responseText</dt>
  <dd>Gets the response text of the response</dd>

  <dt>responseObject</dt>
  <dd>Gets the response object for the response</dd>
</dl>

### Methods ###
<dl>
  <dt>getAllResponseHeaders()</dt>
  <dd>Gets all of the response headers in a single string</dd>

  <dt>getResponseHeader(String)</dt>
  <dd>Gets the value for the named response header</dd>
</dl>

### Requirements ###
* **Supported Platforms:** Browser
* **Module:** [[httpclient|httpclient module]]
* **Library:** httpclient.ts

### See Also ###
* [[HttpRequest|HttpRequest class]]
* [[HttpClient|HttpClient class]]