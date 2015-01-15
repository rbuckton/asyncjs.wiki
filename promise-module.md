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
  <dt>interface [[IPromise]]&lt;T&gt;</dt>
  <dd>Describes a compatible promise implementation.</dd>

  <dt>class [[Promise]]&lt;T&gt;</dt>
  <dd>Represents the completion of an asynchronous operation.</dd>
</dl>

### Imports ###
* [[module "task"|task module]]

### Imported By ###
* [[module "async"|async module]]
* [[module "httpclient"|httpclient module]]
* [[module "deferred"|deferred module]]

### Requirements ###
* **Supported Platforms:** TBD
* **Module:** [[promise|promise module]]
* **Library:** promise.ts

### See Also ###
* [[module "cancellation"|cancellation module]]