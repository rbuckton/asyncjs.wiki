A source for cancellation.

### Syntax ###
```js
export class CancellationTokenSource {
  constructor(delay: number, ...links: CancellationToken[]);
  constructor(delay: number, links: CancellationToken[]);
  constructor(...links: CancellationToken[]);
  constructor(links: CancellationToken[]);
  public canceled: Boolean;
  public reason: any;
  public token: CancellationToken;
  public cancel(reason?: any): void;
  public cancelAfter(delay: number, reason?: any): void;
  public close(): void;
}
```

### Constructors ###
<dl>
  <dt>new CancellationTokenSource(delay: number, links: ...CancellationToken[])</dt>
  <dd>Creates a new <strong>CancellationTokenSource</strong> that cancels after the supplied delay, optionally linked to one or more tokens</dd>

  <dt>new CancellationTokenSource(delay: number, links: CancellationToken[])</dt>
  <dd>Creates a new <strong>CancellationTokenSource</strong> that cancels after the supplied delay, optionally linked to one or more tokens</dd>

  <dt>new CancellationTokenSource(links: ...CancellationToken[])</dt>
  <dd>Creates a new <strong>CancellationTokenSource</strong>, optionally linked to one or more tokens</dd>

  <dt>new CancellationTokenSource(links: CancellationToken[])</dt>
  <dd>Creates a new <strong>CancellationTokenSource</strong>, optionally linked to one or more tokens</dd>
</dl>

### Properties ###
<dl>
  <dt>canceled: boolean</dt>
  <dd>Gets a value indicating whether the token has received a cancellation signal.</dd>

  <dt>reason: any</dt>
  <dd>Gets the reason for cancellation, if one was supplied.</dd>

  <dt>token: CancellationToken</dt>
  <dd>Gets the [[CancellationToken]] for this source.</dd>
</dl>

### Methods ###
<dl>
  <dt>cancel(reason: any?): void</dt>
  <dd>Signals the source is canceled.</dd>

  <dt>cancelAfter(delay: number, reason: any?): void</dt>
  <dd>Signals the source is canceled after a delay</dd>

  <dt>close(): void</dt>
  <dd>Closes the <strong>CancellationTokenSource</strong>, preventing any future cancellation signal.</dd>
</dl>

### Requirements ###
* **Supported Platforms:** TBD
* **Module:** [[cancellation|cancellation module]]
* **Library:** cancellation.ts

### See Also ###
* [[CancellationToken]]