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
  <dt>canceled</dt>
  <dd>Gets a value indicating whether the token has received a cancellation signal.</dd>

  <dt>reason</dt>
  <dd>Gets the reason for cancellation, if one was supplied.</dd>
</dl>

### Methods ###
<dl>
  <dt>throwIfCancelled()</dt>
  <dd>Throws an `Error` if the token has received a cancellation signal.</dd>

  <dt>register(Function)</dt>
  <dd>Registers a callback used to perform additional cleanup when the token is canceled, and returns a [[CancellationRegistration|CancellationRegistration interface]] that can be used to unregister the callback.</dd>
</dl>

### Requirements ###
* **Supported Platforms:** TBD
* **Module:** [[cancellation|cancellation module]]
* **Library:** cancellation.ts

### See Also ###
* [[CancellationTokenSource|CancellationTokenSource class]]
* [[CancellationRegistration|CancellationRegistration interface]]