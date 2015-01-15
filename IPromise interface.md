Describes a compatible promise implementation.

### Syntax ###
```TypeScript
export interface IPromise<T> {
  then<TResult>(onfulfilled: (value: T) => TResult | IPromise<TResult>, onrejected: (reason: any) => TResult | IPromise<TResult>): IPromise<TResult>;
}
```

### Type Parameters ###
<dl>
  <dt>[[T|IPromise interface]]</dt>
  <dd>The type of the result produced by the underlying promise implementation.</dd>
</dl>

### Constructors ###
*none*

### Methods ###
<dl>
  <dt>then(Function, Function)</dt>
  <dd>Attaches callbacks for the resolution and/or rejection of the underlying promise implementation.</dd>
</dl>

### Requirements ###
* **Supported Platforms:** TBD
* **Module:** [[promise|promise module]]
* **Library:** promise.ts

### See Also ###
* [[Promise|Promise class]]