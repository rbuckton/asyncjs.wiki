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
  <dt>new CancellationTokenSource(number, ...CancellationToken[])</dt>
  <dd>Creates a new <strong>CancellationTokenSource</strong> that cancels after the supplied delay, optionally linked to one or more tokens</dd>

  <dt>new CancellationTokenSource(number, CancellationToken[])</dt>
  <dd>Creates a new <strong>CancellationTokenSource</strong> that cancels after the supplied delay, optionally linked to one or more tokens</dd>

  <dt>new CancellationTokenSource(...CancellationToken[])</dt>
  <dd>Creates a new <strong>CancellationTokenSource</strong>, optionally linked to one or more tokens</dd>

  <dt>new CancellationTokenSource(CancellationToken[])</dt>
  <dd>Creates a new <strong>CancellationTokenSource</strong>, optionally linked to one or more tokens</dd>
</dl>

### Properties ###
<dl>
  <dt>canceled</dt>
  <dd>Gets a value indicating whether the token has received a cancellation signal.</dd>

  <dt>reason</dt>
  <dd>Gets the reason for cancellation, if one was supplied.</dd>

  <dt>token</dt>
  <dd>Gets the [[CancellationToken|CancellationToken interface]] for this source.</dd>
</dl>

### Methods ###
<dl>
  <dt>cancel(any?)</dt>
  <dd>Signals the source is canceled.</dd>

  <dt>cancelAfter(number, any?)</dt>
  <dd>Signals the source is canceled after a delay</dd>

  <dt>close()</dt>
  <dd>Closes the <strong>CancellationTokenSource</strong>, preventing any future cancellation signal.</dd>
</dl>

### Requirements ###
* **Supported Platforms:** TBD
* **Module:** [[cancellation|cancellation module]]
* **Library:** cancellation.ts

### See Also ###
* [[CancellationToken|CancellationToken interface]]