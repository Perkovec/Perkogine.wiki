> [Wiki](Home) &#9656; [API Reference](API-Reference) &#9656; [math](Math) &#9656; Vector2D

2D vector.

#### Example
```javascript
var a = new Perkogine.Vector2D();

a.add(Perkogine.Vector2D.left);
```

#### Constructor
Perkogine.Vector2D( [x]():``number``, [y]():``number`` )

#### Static
.[left]()

.[right]()

.[top]()

.[bottom]()

#### Properties
.[x]()

.[y]()

#### Methods

.[set]() ( [x]():``number``, [y]():``number`` ) : [this]()

.[clone]() ( ) : [Vector2D]()

.[copy]() ( [original]():``Vector2D`` ) : [this]()

.[distanceTo]() ( [secondVector]():``Vector2D`` ) : [number]()

.[add]() ( [vector]():``Vector2D`` ) : [this]()

.[addScalar]() ( [scalar]():``number`` ) : [this]()

.[multiply]() ( [vector]():``Vector2D`` ) : [this]()

.[multiplyScalar]() ( [scalar]():``number`` ) : [this]()

.[sub]() ( [vector]():``Vector2D`` ) : [this]()

.[subScalar]() ( [scalar]():``number`` ) : [this]()

.[divide]() ( [vector]():``Vector2D`` ) : [this]()

.[divideScalar]() ( [scalar]():``number`` ) : [this]()

.[clamp]() ( [min]():``number``, [max]():``number`` ) : [this]()

.[negate]() ( ) : [this]()

.[subScalar]() ( [scalar]():``number`` ) : [this]()

.[length]() ( ) : [number]()

.[setLength]() ( [length]():``number`` ) : [this]()

.[clampLength]() ( [min]():``number``, [max]():``number`` ) : [this]()

.[clampXProp]() ( [min]():``number``, [max]():``number`` ) : [this]()

.[clampYProp]() ( [min]():``number``, [max]():``number`` ) : [this]()