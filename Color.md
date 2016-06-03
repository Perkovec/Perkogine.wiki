> [Wiki](Home) &#9656; [API Reference](API-Reference) &#9656; [Core](Core) &#9656; Color

Manage color.

#### Examples
```javascript
var color = new Perkogine.Color();
```
```javascript
var color = new Perkogine.Color('#0F0');
```
```javascript
var color = new Perkogine.Color('#00FF00');
```
```javascript
var color = new Perkogine.Color(0, 1, 0);
```
```javascript
var color = new Perkogine.Color('rgb(0, 255, 0)');
```
```javascript
var color = new Perkogine.Color('rgba(0, 255, 0, 255)');
```

#### Constructor
Perkogine.Color( [r](), [g](), [b]() )

#### Properties
All properties are optional. The default color (without properties) - white.

.[r]() :`` number/string`` - the red component of the color if arguments [g]() and [b]() are defined. If they are not defined, it can be a CSS-style string or a hexademical.

.[g]() :`` number`` - the green component of the color.

.[b]() :`` number`` - the blue component of the color.
#### Methods

.[set]() ( [value]():``number/string`` )

.[setRGB]() ( [r]():``number``, [g]():``number``, [b]():``number`` )

.[setHEX]() ( [hex]():``number`` )

.[setFromStyle]() ( [value]():``string`` )

.[getHEX]() () : ``number``

.[getHEXString]() () : ``string``

.[toArray]() () : ``array``