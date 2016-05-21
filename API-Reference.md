> [Wiki](Home) &#9656; API Reference

Everything in Perkogine is scoped under the "Perkogine" namespace.

**[Core](#core)**
* [Renderer](Renderer)
* [Scene](Scene)

**[Math](#math)**
* Math
* Vector2D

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

#### Math
* Math
    * Renderer.UUID
* Vector2D
    * constructor
    * Vector2D.set
    * Vector2D.clone
    * Vector2D.copy
    * Vector2D.distanceTo
    * Vector2D.add
    * Vector2D.addScalar
    * Vector2D.multiply
    * Vector2D.multiplyScalar
    * Vector2D.sub
    * Vector2D.subScalar
    * Vector2D.divide
    * Vector2D.divideScalar
    * Vector2D.clamp
    * Vector2D.clampScalar
    * Vector2D.negate
    * Vector2D.length
    * Vector2D.setLength
    * Vector2D.clampLength
    * Vector2D.clampXProp
    * Vector2D.clampYProp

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