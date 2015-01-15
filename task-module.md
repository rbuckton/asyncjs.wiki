Exports various scheduling functions.

### Syntax ###
```ts
declare module "task" {
  export type Handle = {};
  export function scheduleTask(task: () => void): Handle;
  export function cancelTask(handle: Handle): void;
}
```

### Exports ###
<dl>
  <dt>type Handle</dt>
  <dd>A task handle, used for cancelling the task.</dd>

  <dt>function scheduleTask(Function)</dt>
  <dd>Schedules a task for later execution/</dd>

  <dt>function cancelTask(Handle)</dt>
  <dd>Canceles a scheduled task.</dd>
</dl>

### Imports ###
* None

### Imported By ###
* [[promise module]]
* [[utils module]]

### Requirements ###
* **Supported Platforms:** Browser, nodejs
* **Module:** [[task|task module]]
* **Library:** task.ts