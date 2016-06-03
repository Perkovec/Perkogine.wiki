> [Wiki](Home) &#9656; [API Reference](API-Reference) &#9656; [Objects](Objects) &#9656; Image

Image geometry.

#### Example
```javascript
var ImageSource = new Image();
ImageSource.onload = function() {
    var image = new Perkogine.Image({
        image: ImageSource
    });
    image.position.set(250, 130);
}
ImageSource.src = 'link_to_image.jpg';
```

#### Constructor
[Object](Object) &#8594;

Perkogine.Image( [parameters]() )

``parameters`` is an optional object with object properties:
* ``image``:Image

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
