Provides an asynchronous mechanism for making HTTP requests.

### Syntax ###
```ts
declare module "httpclient" {
  export class Uri;
  export module QueryString;
  export class HttpRequest;
  export class HttpResponse;
  export class HttpClient;
  export interface HttpError extends Error;
}
```

### Exports ###
<dl>
  <dt>class [[Uri|Uri class]]</dt>
  <dd>Represents a URI or URL</dd>

  <dt>module [[QueryString|QueryString module]]</dt>
  <dd>Utilties to parse and stringify a querystring</dd>

  <dt>class [[HttpRequest|HttpRequest class]]</dt>
  <dd>Information about an HTTP request</dd>

  <dt>class [[HttpResponse|HttpResponse class]]</dt>
  <dd>Information about an HTTP response</dd>

  <dt>class [[HttpClient|HttpClient class]]</dt>
  <dd>A client for making asynchronous HTTP requests</dd>

  <dt>interface [[HttpError|HttpError interface]]</dt>
  <dd>An error raised during an HTTP request</dd>
</dl>

### Imports ###
* [[promise module]]
* [[cancellation module]]

### Imported By ###
* [[async module]]

### Requirements ###
* **Supported Platforms:** Browser
* **Module:** [[httpclient|httpclient module]]
* **Library:** httpclient.ts