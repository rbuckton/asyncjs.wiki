Exports various asynchronous utility functions.

### Syntax ###
```ts
declare module "utils" {
  export function sleep(delay?: number, token?: CancellationToken): Promise<void>;
}
```

### Exports ###
<dl>
  <dt>function sleep(Number?,CancellationToken?)</dt>
  <dd>Creates a [[Promise|Promise class]] that is resolved after the provided delay.</dd>
</dl>

### Imports ###
* [[promise module]]
* [[cancellation module]]
* [[task module]]

### Imported By ###
* [[async module]]

### Requirements ###
* **Supported Platforms:** Browser, nodejs
* **Module:** [[utils|utils module]]
* **Library:** utils.ts