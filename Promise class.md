Represents the completion of an asynchronous operation.

### Syntax ###
```TypeScript
export declare class Promise<T> {
    constructor(init: (resolve: (value?: IPromise<T> | T) => void, reject: (reason?: any) => void) => void);
    public static resolve<T>(value: IPromise<T> | T): Promise<T>;
    public static resolve(): Promise<void>;
    public static reject<T>(reason: any): Promise<T>;
    public static reject(reason: any): Promise<void>;
    public static all<T>(values: Array<IPromise<T> | T>): Promise<T[]>;
    public static all(values: IPromise<void>[]): Promise<void>;
    public static race<T>(values: Array<IPromise<T> | T>): Promise<T>;
    public then<TResult>(onfulfilled?: (value: T) => IPromise<TResult> | TResult, onrejected?: (reason: any) => IPromise<TResult> | TResult): Promise<TResult>;
    public catch(onrejected: (reason: any) => IPromise<T> | T): Promise<T>;
    public finally(onsettled: () => IPromise<void> | void): Promise<T>;
}
```

### Type Parameters ###
<dl>
 <dt>[[T|Promise class]]</dt>
 <dd>The type of the result produced by this <strong>Promise</strong>.</dd>
</dl>

### Constructors ###
<dl>
  <dt>new Promise(Function)</dt>
  <dd>Creates a new instance of the Promise class.</dd>
</dl>

### Methods ###
<dl>
  <dt>static resolve(any?)</dt>
  <dd>Creates a Promise that is resolved with the provided value.</dd>

  <dt>static reject(any)</dt>
  <dd>Creates a Promise that is rejected with the provided reason.</dd>

  <dt>static all(Array)</dt>
  <dd>Creates a Promise that is resolved with an array of results when all of the provided Promises resolve, or rejected when any Promise is rejected.</dd>

  <dt>static race(Array)</dt>
  <dd>Creates a Promise that is resolved or rejected when any of the provided Promises are resolved or rejected.</dd>

  <dt>then(Function?, Function?)</dt>
  <dd>Attaches callbacks for the resolution and/or rejection of the <strong>Promise</strong>.</dd>

  <dt>catch(Function)</dt>
  <dd>Attaches a callback for only the rejection of the <strong>Promise</strong>.</dd>

  <dt>finally(Function)</dt>
  <dd>Attaches a callback for that is executed regardless of the resolution or rejection of the <strong>Promise</strong>.</dd>
</dl>

### Requirements ###
* **Supported Platforms:** TBD
* **Module:** [[promise|promise module]]
* **Library:** promise.ts

### See Also ###
* [[IPromise|IPromise interface]]<T>