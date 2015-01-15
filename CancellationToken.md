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

### Constructors ###
*none*

### Properties ###
<dl>
  <dt>`canceled` property</dt>
  <dd>Gets a value indicating whether the token has received a cancellation signal.</dd>

  <dt>`reason` property</dt>
  <dd>Gets the reason for cancellation, if one was supplied.</dd>
</dl>

### Methods ###
<dl>
  <dt>`throwIfCancelled()` method</dt>
  <dd>Throws an `Error` if the token has received a cancellation signal.</dd>

  <dt>`register(Function)` method</dt>
  <dd>Requests a callback when the token receives a cancellation signal, to perform additional cleanup.</dd>
</dl>

### Requirements ###
* **Supported Platforms:** TBD

### See Also ###
* [[CancellationTokenSource]] class
* [[CancellationRegistration]] interface