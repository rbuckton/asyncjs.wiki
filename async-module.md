The main entrypoint for the Asynchronous Coordination library.

### Syntax ###
```ts
declare module "async" {
  export interface IPromise<T>;
  export class Promise<T>;
  export interface CancellationToken;
  export interface CancellationRegistration;
  export class CancellationTokenSource;
  export class Deferred<T>;
  export function sleep(delay?: number, token?: CancellationToken): Promise<void>;
}
```

### Exports ###
<dl>
  <dt>interface [[IPromise|IPromise interface]]&lt;T&gt;</dt>
  <dd>Describes a compatible promise implementation.</dd>

  <dt>class [[Promise|Promise class]]&lt;T&gt;</dt>
  <dd>Represents the completion of an asynchronous operation.</dd>

  <dt>class [[CancellationTokenSource|CancellationTokenSource class]]</dt>
  <dd>A source for cancellation.</dd>

  <dt>interface [[CancellationToken|CancellationToken interface]]</dt>
  <dd>A token used to receive a cancellation signal.</dd>

  <dt>interface [[CancellationRegistration|CancellationRegistration interface]]</dt>
  <dd>An object used to unregister a callback delegate registered to a [[CancellationToken|CancellationToken interface]].</dd>

  <dt>class [[Deferred|Deferred class]]&lt;T&gt;</dt>
  <dd>Creates and controls the lifetime of a [[Promise|Promise class]]</dd>

  <dt>function sleep(Number?,CancellationToken?)</dt>
  <dd>Creates a [[Promise|Promise class]] that is resolved after the provided delay</dd>
</dl>

### Imports ###
* [[promise module]]
* [[cancellation module]]
* [[deferred module]]
* [[utils module]]

### Imported By ###
* None

### Requirements ###
* **Supported Platforms:** Browser, nodejs
* **Module:** [[async|async module]]
* **Library:** async.ts