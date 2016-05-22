> [Wiki](Home) &#9656; [API Reference](API-Reference) &#9656; [Objects](Objects) &#9656; Circle

Circle geometry.

#### Example
```javascript
var circle = new Perkogine.Circle({
    radius: 50,
    color: 'green'
});
circle.position.set(250, 130);
```

#### Constructor
[Object](Object) &#8594;

Perkogine.Circle( [parameters]() )

``parameters`` is an optional object with object properties:
* ``color``:string
* ``borderColor``:string
* ``borderWidth``:number
* ``texture``:Image
* ``radius``:number

#### Properties
.[color]()

.[borderColor]()

.[borderWidth]()

.[texture]()

.[radius]()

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
