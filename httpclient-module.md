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
  <dt>class [[Uri]]</dt>
  <dd>Represents a URI or URL</dd>

  <dt>module [[QueryString]]</dt>
  <dd>Utilties to parse and stringify a querystring</dd>

  <dt>class [[HttpRequest]]</dt>
  <dd>Information about an HTTP request</dd>

  <dt>class [[HttpResponse]]</dt>
  <dd>Information about an HTTP response</dd>

  <dt>class [[HttpClient]]</dt>
  <dd>A client for making asynchronous HTTP requests</dd>

  <dt>interface [[HttpError]]</dt>
  <dd>An error raised during an HTTP request</dd>
</dl>

### Imports ###
* [[promise module]]
* [[cancellation module]]

### Imported By ###
* [[async module]]

### Requirements ###
* **Supported Platforms:** TBD
* **Module:** [[httpclient|httpclient module]]
* **Library:** httpclient.ts