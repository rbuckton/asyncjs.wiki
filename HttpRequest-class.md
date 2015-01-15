Describes a request to be executed asynchronously using HTTP.

### Syntax ###
```ts
export class HttpRequest {
  constructor(method?: string, url?: string | Uri);
  public body: any;
  public method: string;
  public url: Url;
  public setRequestHeader(key: string, value: string): void;
}
```

### Constructors ###
<dl>
  <dt>new HttpRequest(String,String|Uri)</dt>
  <dd>Creates a new <strong>HttpRequest</strong></dd>
</dl>

### Properties ###
<dl>
  <dt>body</dt>
  <dd>Gets or sets the body of the request</dd>

  <dt>method</dt>
  <dd>Gets or sets the HTTP method for the request</dd>

  <dt>url</dt>
  <dd>Gets or sets the url for the request</dd>
</dl>

### Methods ###
<dl>
  <dt>setRequestHeader(String,String)</dt>
  <dd>Sets a named request header</dd>
</dl>

### Requirements ###
* **Supported Platforms:** Browser
* **Module:** [[httpclient|httpclient module]]
* **Library:** httpclient.ts

### See Also ###
* [[HttpResponse|HttpResponse class]]
* [[HttpClient|HttpClient class]]