> [Wiki](Home) &#9656; [API Reference](API-Reference) &#9656; [Objects](Objects) &#9656; Sprite

Sprite geometry.

#### Example
```javascript
var ImageSource = new Image();
ImageSource.onload = function() {
    var sprite = new Perkogine.Sprite({
        image: ImageSource,
        sheetData: {
            width: 512,
            height: 256,
            numFrames: 8
        },
        sequenceData: {
            normalRun: {
                start: 1,
                count: 8,
                time: 800
            }
        }
    });
    sprite.position.set(250, 130);
    sprite.run('normalRun');
}
ImageSource.src = 'link_to_image.jpg';
```

#### Constructor
[Object](Object) &#8594;

Perkogine.Image( [parameters]() )

``parameters`` is an optional object with object properties:
* ``image``:Image
* ``sheetData``:Object
* ``sequenceData``:Object

#### Properties
.[image]()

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

.[run]() ( )