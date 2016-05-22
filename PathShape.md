> [Wiki](Home) &#9656; [API Reference](API-Reference) &#9656; [Objects](Objects) &#9656; PathShape

PathShape geometry.

#### Example
```javascript
var pointCount = 20;
var radius = 100;
var points = [];
var angle;
        
for (var i = 0; i < pointCount; ++i) {
    angle = 360 / pointCount * i * Perkogine.Deg2Rad;
    points.push(new Perkogine.Vector2D(
        Math.cos(angle) * radius,
        Math.sin(angle) * radius
    ));
}
        
var shape = new Perkogine.PathShape({
    points: points,
    color: 'orange',
    borderColor: 'black',
    borderWidth: 2
})
shape.position.set(250, 250);
```

#### Constructor
[Object](Object) &#8594;

Perkogine.PathShape( [parameters]() )

``parameters`` is an optional object with object properties:
* ``color``:string
* ``borderColor``:string
* ``borderWidth``:number
* ``texture``:Image
* ``points``:Array ( Vector2D )

#### Properties
.[points]()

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
