Represents a URI or URL.

### Syntax ###
```TypeScript
export class Uri {
  constructor(uri: string);
  constructor(baseUri: string | Uri, uri: string | Uri);
  public protocol: string;
  public hostname: string;
  public port: number;
  public pathname: string;
  public search: string;
  public hash: string;
  public absolute: boolean;
  public scheme: string;
  public host: string;
  public static parse(uri: string): Uri;
  public static combine(baseUri: string | Uri, uri: string | Uri): Uri;
  public isSameOrigin(uri: string | Uri): boolean;
  public toString(): string;
}
```

### Constructors ###
<dl>
  <dt>new Uri(String)</dt>
  <dd>Creates a new <strong>Uri</strong> for the provided uri text.</dd>

  <dt>new Uri(String|Uri,String|Uri)</dt>
  <dd>Creates a new <strong>Uri</strong> relative to the provided uri.</dd>
</dl>

### Properties ###
<dl>
  <dt>origin</dt>
  <dd>Gets the origin of the Uri</dd>

  <dt>scheme</dt>
  <dd>Gets the scheme for the uri (e.g. 'http://'')</dd>

  <dt>protocol</dt>
  <dd>The protocol for the Uri (e.g. 'http')</dd>

  <dt>host</dt>
  <dd>Gets the host for the uri, including the hostname and port</dd>

  <dt>hostname</dt>
  <dd>The hostname for the Uri</dd>

  <dt>port</dt>
  <dd>The port number for the Uri</dd>

  <dt>pathname</dt>
  <dd>The path name for the Uri</dd>

  <dt>search</dt>
  <dd>The search portion of the path, also known as the querystring</dd>

  <dt>hash</dt>
  <dd>The fragment portion of the path</dd>

  <dt>isAbsolute</dt>
  <dd>Gets a value indicating whether the Uri is an absolute url</dd>
</dl>

### Methods ###
<dl>
  <dt>static parse(String)</dt>
  <dd>Parses the provided uri string</dd>
  
  <dt>static combine(String|Uri,String|Uri)</dt>
  <dd>Combines two uris</dd>

  <dt>isSameOrigin(String|Uri)</dt>
  <dd>Determines whether the provided Uri has the same origin as this Uri</dd>

  <dt>toString()</dt>
  <dd>Gets the string representation of the Uri</dd>
</dl>

### Requirements ###
* **Supported Platforms:** Browser
* **Module:** [[httpclient|httpclient module]]
* **Library:** httpclient.ts
