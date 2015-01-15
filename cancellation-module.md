The **cancellation** module exports the primary classes needed for cancellation of asynchronous operations.

### Syntax ###
```ts
declare module "cancellation" {
  export class CancellationTokenSource;
  export interface CancellationToken;
  export interface CancellationRegistration;
}
```

### Exports ###
<dl>
  <dt>class [[CancellationTokenSource]]</dt>
  <dd>A source for cancellation.</dd>

  <dt>interface [[CancellationToken]]</dt>
  <dd>A token used to receive a cancellation signal.</dd>

  <dt>interface [[CancellationRegistration]]</dt>
  <dd>An object used to unregister a callback delegate registered to a [[CancellationToken]].</dd>
</dl>

### Imports ###
*none*

### Imported By ###
* [[module "async"|async module]]
* [[module "httpclient"|httpclient module]]

### Requirements ###
* **Supported Platforms:** TBD
* **Module:** [[cancellation|cancellation module]]
* **Library:** cancellation.ts

### See Also ###
* [[module "promise"|promise module]]