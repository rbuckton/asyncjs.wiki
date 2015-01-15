The **promise** module exports the primary classes needed for promise asynchrony.

### Syntax ###
```ts
declare module "promise" {
  export interface IPromise<T>;
  export class Promise<T>;
}
```

### Exports ###
<dl>
  <dt>interface [[IPromise|IPromise interface]]&lt;T&gt;</dt>
  <dd>Describes a compatible promise implementation.</dd>

  <dt>class [[Promise|Promise class]]&lt;T&gt;</dt>
  <dd>Represents the completion of an asynchronous operation.</dd>
</dl>

### Imports ###
* [[task module]]

### Imported By ###
* [[async module]]
* [[httpclient module]]
* [[deferred module]]

### Requirements ###
* **Supported Platforms:** TBD
* **Module:** [[promise|promise module]]
* **Library:** promise.ts

### See Also ###
* [[cancellation module]]