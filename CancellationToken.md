Propagates notifications that operations should be cancelled.

### Syntax ###
```js
export interface CancellationToken {
  canceled: boolean;
  reason: any;
  throwIfCanceled(): void;
  register(callback: (reason: any) => void): CancellationRegistration;
}
```

### Properties ###
<dl>
  <dt>canceled: boolean</dt>
  <dd>Gets a value indicating whether the token has received a cancellation signal.</dd>

  <dt>reason: any</dt>
  <dd>Gets the reason for cancellation, if one was supplied.</dd>
</dl>

### Methods ###
<dl>
  <dt>throwIfCancelled(): void</dt>
  <dd>Throws an `Error` if the token has received a cancellation signal.</dd>

  <dt>register(callback: (reason: any) => void): CancellationRegistration</dt>
  <dd>Requests a callback when the token receives a cancellation signal, to perform additional cleanup.</dd>
</dl>

### Requirements ###
* **Supported Platforms:** TBD
* **Module:** [[cancellation|cancellation module]]
* **Library:** cancellation.ts

### See Also ###
* [[CancellationTokenSource]]
* [[CancellationRegistration]]