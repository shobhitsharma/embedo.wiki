## API Methods

Embedo exposes following functions that you need after including the library:

### .load()

The `.load()` function is all what you need to embed third party content given under following arguments. 

```js
embedo.load(<HTMLElement{}>, <URL[string|Array]>, <options[{}*optional]>)
```

Due to incongruent third party restrictions regarding sizes, additional functionality called `automagic` is added, which basically auto-scales the container to fit within DOM without overflowing (enabled by default unless `strict` is set to `true`). 

### .render()

For single instance with similar arguments, render method can also be called.

```js
embedo.render(<HTMLElement{}>, <URL[string]>, <options[{}*optional]>, <callback|Function>)
```

### .refresh()

The `embedo.refresh()` method can be called explicitly when you have a `change` or `resize` event, which re-calculates the dimensions of generated content.

```js
// Refresh single container
embedo.refresh(document.getElementById('my-element-id'));

// Refresh all embedo instances
embedo.refresh();
```

### .destroy()

The `embedo.destroy()` method can be called explicitly when wish to remove and unbind embedo instance(s).

```js
// Destroy single container
embedo.destroy(document.getElementById('my-element-id'));

// Destroys all embedo instances
embedo.destroy();
```

## Event Listeners

Embedo has internal event listeners implemented which emits following events:

| Listeners   | Methods  |  Description                                |
| ------------|----------|---------------------------------------------|
| `watch`     | on/once/off   |  When an element has loaded or size is modified in DOM|
| `refresh`   | on/once/off   |  When a refresh event is finished      |
| `destroy`   | on/once/off   |  When embedo instance(s) are destroyed |
| `error`     | on/once/off   |  Exception handler happened during embed |

During lifecycle of Embedo class, all instances are stored in memory to emit and handle necessary events for DOM. They listen to any change in size, destroyed or refreshed instances all in once place. The arguments contain meta data which helps to log and understand which particular instance has been called.

```js
embedo.on('watch', (request) => {});
embedo.on('refresh', (request, data) => {});
embedo.on('destroy', (request) => {});
embedo.on('error', (error) => {});
```
