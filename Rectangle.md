> [Wiki](Home) &#9656; [API Reference](API-Reference) &#9656; [Objects](Objects) &#9656; Rectangle

Rectangle geometry.

#### Example
```javascript
var rectangle = new Perkogine.Rectangle({
    width: 100,
    height: 100,
    color: 'black'
});
rectangle.position.set(250, 250);
```

#### Constructor
[Object](Object) &#8594;

Perkogine.Rectangle( [parameters]() )

``parameters`` is an optional object with object properties:
* ``color``:string
* ``borderColor``:string
* ``borderWidth``:number
* ``texture``:Image
* ``width``:number
* ``height``:number

#### Properties
.[color]()

.[borderColor]()

.[borderWidth]()

.[texture]()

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
