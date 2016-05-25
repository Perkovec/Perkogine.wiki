> [Wiki](Home) &#9656; [API Reference](API-Reference) &#9656; [Objects](Objects) &#9656; Line

Line geometry.

#### Example
```javascript
var line = new Perkogine.Line({
    start: new Perkogine.Vector2D(0, 100),
    end: new Perkogine.Vector2D(100, 100)
});
```

#### Constructor
[Object](Object) &#8594;

Perkogine.Line( [parameters]() )

``parameters`` is an optional object with object properties:
* ``borderColor``:string
* ``borderWidth``:number
* ``start``:Vector2D
* ``end``:Vector2D

#### Properties
.[start]()

.[end]()

.[borderColor]()

.[borderWidth]()

.[position]()

.[rotation]()

.[scale]()

.[width]()

.[height]()

.[bounds]()

.[layer]()

.[UUID]()

#### Methods

.[clone]() ( ) : [this]()
