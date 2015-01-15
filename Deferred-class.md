Creates and controls the lifetime of a [[Promise|Promise class]]. 

### Syntax ###
```TypeScript
export declare class Deferred<T> {
    public promise: Promise<T>;
    public resolve(value?: IPromise<T> | T): void;
    public reject(reason: any): void;
}
```

### Type Parameters ###
<dl>
 <dt>[[T|Deferred class]]</dt>
 <dd>The type of the result produced by this <strong>Deferred</strong>.</dd>
</dl>

### Constructors ###
<dl>
  <dt>new Deferred()</dt>
  <dd>Creates a new instance of the <strong>Deferred</strong> class.</dd>
</dl>

### Properties ###
<dl>
  <dt>promise</dt>
  <dd>Gets the promise associated with this <strong>Deferred</strong> instance.</dd>
</dl>

### Methods ###
<dl>
  <dt>resolve(any?)</dt>
  <dd>Resolves the promise with the provided value.</dd>

  <dt>reject(any)</dt>
  <dd>Rejects the promise with the provided value.</dd>
</dl>

### Requirements ###
* **Supported Platforms:** TBD
* **Module:** [[deferred|deferred module]]
* **Library:** deferred.ts

### See Also ###
* [[Promise|Promise class]]<T>
* [[IPromise|IPromise interface]]<T>