Performs asynchronous HTTP operations.

### Syntax ###
```ts
export class HttpClient {
  constructor(baseUrl?: string | Uri);
  public baseUrl: Uri;
  public withCredentials: Boolean;
  public timeout: number;
  public username: string;
  public password: string;
  public close(): void;
  public setRequestHeader(key: string, value: string): void;
  public getStringAsync(url: string | Uri): Promise<string>;
  public getAsync(url: string | Uri, token?: CancellationToken): Promise<HttpResponse>;
  public getJsonpAsync<T>(url: string | Uri, callbackArg?: string, noCache?: boolean, token?: CancellationToken): Promise<T>;
  public postAsync(url: string | Uri, body: any, token?: CancellationToken): Promise<HttpResponse>;
  public postAsJsonAsync(url: string | Uri, value: any, jsonReplacer?: any[] | ((key: string, value: any) => string), token?: CancellationToken): Promise<HttpResponse>;
  public putAsync(url: string | Uri, body: any, token?: CancellationToken): Promise<HttpResponse>;
  public putAsJsonAsync(url: string | Uri, value: any, jsonReplacer?: any[] | ((key: string, value: any) => string), token?: CancellationToken): Promise<HttpResponse>;
  public deleteAsync(url: string | Uri, token?: CancellationToken): Promise<HttpResponse>;
  public sendAsync(request: HttpRequest, token?: CancellationToken): Promise<HttpResponse>;
}
```

### Constructors ###
<dl>
  <dt>new HttpClient(String|Uri?)</dt>
  <dd>Creates a new <strong>HttpClient</strong></dd>
</dl>

### Properties ###
<dl>
  <dtbaseUrl property</dt>
  <dd>Gets or sets the base url for the client</dd>

  <dt>withCredentials</dt>
  <dd>Gets or sets a value indicating whether cookies should be sent to a cross-origin request</dd>

  <dt>timeout</dt>
  <dd>Gets or sets the number of milliseconds to wait before the request should timeout</dd>

  <dt>username</dt>
  <dd>Gets or sets the username for the request</dd>

  <dt>password</dt>
  <dd>Gets or sets the password for the request</dd>
</dl>

### Methods ###
<dl>
  <dt>close()</dt>
  <dd>Closes the client and cancels all pending requests</dd>

  <dt>setRequestHeader(String,String)</dt>
  <dd>Sets a value for a default named request header</dd>

  <dt>getStringAsync(String|Uri)</dt>
  <dd>Gets the response text from the requested url</dd>

  <dt>getAsync(String|Uri,CancellationToken?)</dt>
  <dd>Gets the response from issuing an HTTP GET to the requested url</dd>

  <dt>postAsync(String|Uri,any,CancellationToken?)</dt>
  <dd>Gets the response from issuing an HTTP POST to the requested url</dd>

  <dt>postJsonAsync(String|Uri,any,any|Function?,CancellationToken?)</dt>
  <dd>Gets the response from issuing an HTTP POST of a JSON serialized value to the requested url</dd>

  <dt>putAsync(String|Uri,any,CancellationToken?)</dt>
  <dd>Gets the response from issuing an HTTP PUT to the requested url</dd>

  <dt>putJsonAsync(String|Uri,any,any|Function?,CancellationToken?)</dt>
  <dd>Gets the response from issuing an HTTP PUT of a JSON serialized value to the requested url</dd>

  <dt>deleteAsync(String|Uri,CancellationToken?)</dt>
  <dd>Gets the response from issuing an HTTP DELETE to the requested url</dd>

  <dt>sendAsync(HttpRequest,CancellationToken?)</dt>
  <dd>Sends the provided request and returns the response</dd>

  <dt>getJsonpAsync(String|Uri,String?,Boolean?,CancellationToken?)</dt>
  <dd>Issues a JSONP request.</dd>
</dl>

### Requirements ###
* **Supported Platforms:** Browser
* **Module:** [[httpclient|httpclient module]]
* **Library:** httpclient.ts

### See Also ###
* [[Uri|Uri class]]
* [[HttpRequest|HttpRequest class]]
* [[HttpResponse|HttpResponse class]]
* [[Promise|Promise class]]
* [[CancellationToken|CancellationToken interface]]