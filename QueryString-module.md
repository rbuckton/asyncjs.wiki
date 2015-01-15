Parses and serializes a querystring.

### Syntax ###
```js
export module QueryString {
    function stringify(obj: { [key: string]: string | number | boolean | (string | number | boolean)[]): string;
    function parse(text: string): { [key: string]: string | number | boolean | (string | number | boolean)[];
}
```

### Methods ###
<dl>
  <dt>stringify(Object)</dt>
  <dd>Converts the provided object literal into a querystring.</dd>
  
  <dt>parse(String)</dt>
  <dd>Parses a querystring into an object.</dd>
</dl>

### Requirements ###
* **Supported Platforms:** Browser
* **Module:** [[httpclient|httpclient module]]
* **Library:** httpclient.ts
