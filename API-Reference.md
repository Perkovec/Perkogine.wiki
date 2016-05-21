> [Wiki](Home) &#9656; API Reference

Everything in Perkogine is scoped under the "Perkogine" namespace.

**[Core](#core)**
* [Renderer](Renderer)
* [Scene](Scene)

**[Math](#math)**
* [Math](Math-functions)
* [Vector2D](Vector2D)

**[Objects](#objects)**
* Object
* Circle
* Ellipse
* Rectangle
* PathShape
* Text

**[Managers](#managers)**
* CountManager
* AssetManager

**[Modules](#modules)**
* Keyboard

# API
#### [Core](Core)
* [Renderer](Renderer)
    * [constructor](Renderer#constructor)
    * [Renderer.clear](Renderer#methods)
    * [Renderer.Render](Renderer#methods)
    * [Renderer.enableLockPointer](Renderer#methods)
* [Scene](Scene)
    * [constructor](Scene#constructor)
    * [Scene.Add](Scene#methods)
    * [Scene.Remove](Scene#methods)

#### [Math](Math)
* [Math](Math-functions)
    * [Math.UUID](Math-functions#methods)
* [Vector2D](Vector2D}
    * [constructor](Vector2D#constructor)
    * [Vector2D.set](Vector2D#methods)
    * [Vector2D.clone](Vector2D#methods)
    * [Vector2D.copy](Vector2D#methods)
    * [Vector2D.distanceTo](Vector2D#methods)
    * [Vector2D.add](Vector2D#methods)
    * [Vector2D.addScalar](Vector2D#methods)
    * [Vector2D.multiply](Vector2D#methods)
    * [Vector2D.multiplyScalar](Vector2D#methods)
    * [Vector2D.sub](Vector2D#methods)
    * [Vector2D.subScalar](Vector2D#methods)
    * [Vector2D.divide](Vector2D#methods)
    * [Vector2D.divideScalar](Vector2D#methods)
    * [Vector2D.clamp](Vector2D#methods)
    * [Vector2D.clampScalar](Vector2D#methods)
    * [Vector2D.negate](Vector2D#methods)
    * [Vector2D.length](Vector2D#methods)
    * [Vector2D.setLength](Vector2D#methods)
    * [Vector2D.clampLength](Vector2D#methods)
    * [Vector2D.clampXProp](Vector2D#methods)
    * [Vector2D.clampYProp](Vector2D#methods)

#### Objects
* Object
    * constructor
    * Object.translate
    * Object.rotate
    * Object.rotateAround
    * Object.copy
    * Object.clone
* Circle
    * constructor
    * Circle.clone
* Ellipse
    * constructor
    * Ellipse.clone
* Rectangle
    * constructor
    * Rectangle.clone
* PathShape
    * constructor
    * PathShape.clone
* Text
    * constructor
    * Text.clone

#### Managers
* CountManager
    * constructor
    * CountManager.tick
* AssetManager
    * constructor
    * AssetManager.loadImages


#### Modules
* Keyboard
    * constructor