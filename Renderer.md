> [Wiki](Home) &#9656; [API Reference](API-Reference) &#9656; [Core](Core) &#9656; Renderer

Renderer displayer you scenes using canvas.
#### Example
```javascript
var renderer = new Perkogine.Renderer({
    parent: document.getElementById('container'),
    width: 800,
    height: 600
});
```

#### Constructor
Perkogine.Renderer( [parameters]() )

``parameters`` is an optional object with object properties:
* ``parent``:Element
* ``width``:number
* ``height``:number
* ``clearColor``:string

#### Properties
.[parent]()

.[width]()

.[height]()

.[clearColor]()

.[domElement]()

.[pointerLocked]()

#### Methods

.[clear]() ( )

.[enableLockPointer]() ( [onlock]():``function``, [onunlock]():``function`` )

.[Render]() ( )