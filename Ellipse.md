> [Wiki](Home) &#9656; [API Reference](API-Reference) &#9656; [Objects](Objects) &#9656; Ellipse

Ellipse geometry.

#### Example
```javascript
var ellipse = new Perkogine.Ellipse({
    width: 100,
    height: 50,
    color: 'red'
});
ellipse.position.set(50, 50);
ellipse.rotation = 45;
```

#### Constructor
[Object](Object) &#8594;

Perkogine.Ellipse( [parameters]() )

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
