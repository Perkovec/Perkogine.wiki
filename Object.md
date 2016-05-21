> [Wiki](Home) &#9656; [API Reference](API-Reference) &#9656; [Objects](Objects) &#9656; Object

Base class for scene objects
#### Constructor
Perkogine.Object( [parameters]() )

``parameters`` is an optional object with object properties:
* ``visible``:boolean
* ``position``:Vector2D
* ``rotation``:number
* ``scale``:number
* ``layer``:number

#### Properties
.[visible]()

.[position]()

.[rotation]()

.[scale]()

.[width]()

.[height]()

.[bounds]()

.[layer]()

.[UUID]()

#### Methods

.[translate]() ( [distance]():``number`` ) : [Object]()

.[rotate]() ( [angle]():``number`` ) : [Object]()

.[rotateAround]() ( [origin]():``Vector2D``, [angle]():``number`` ) : [Object]()

.[copy]() ( [original]():``Object`` ) : [Object]()

.[clone]() ( ) : [Object]()

