> [Wiki](Home) &#9656; [API Reference](API-Reference) &#9656; [Objects](Objects) &#9656; Text

PathShape geometry.

#### Example
```javascript
var text = new Perkogine.Text({
    text: 'Hello world!',
    fontSize: 50
});
text.position.set(250, 250);
```

#### Constructor
[Object](Object) &#8594;

Perkogine.Text( [parameters]() )

``parameters`` is an optional object with object properties:
* ``color``:string
* ``borderColor``:string
* ``borderWidth``:number
* ``texture``:Image
* ``font``:string
* ``fontSize``:number
* ``text``:string

#### Properties
.[font]()

.[fontSize]()

.[text]()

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
