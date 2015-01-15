An object used to unregister a callback delegate registered to a [[CancellationToken]].

### Syntax ###
```js
export interface CancellationRegistration {
  unregister(): void;
}
```

### Methods ###
<dl>
  <dt>unregister()</dt>
  <dd>Unregisters the callback.</dd>
</dl>

### Requirements ###
* **Supported Platforms:** TBD
* **Module:** [[cancellation|cancellation module]]
* **Library:** cancellation.ts

### See Also ###
* [[CancellationToken|CancellationToken interface]]