> [Wiki](Home) &#9656; API Reference

Everything in Perkogine is scoped under the "Perkogine" namespace.

**[Core](#core)**
* [Renderer](Renderer)
* [Scene](Scene)

**[Math](#math)**
* [Math](Math-functions)
* [Vector2D](Vector2D)

**[Objects](#objects)**
* [Object](Object)
* [Circle](Circle)
* [Ellipse](Ellipse)
* [Rectangle](Rectangle)
* [PathShape](PathShape)
* [Text](Text)

**[Managers](#managers)**
* [CountManager](CountManager)
* [AssetManager](AssetManager)

**[Modules](#modules)**
* [Keyboard](Keyboard)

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
* [Vector2D](Vector2D)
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

#### [Objects](Objects)
* [Object](Object)
    * [constructor](Object#constructor)
    * [Object.translate](Object#methods)
    * [Object.rotate](Object#methods)
    * [Object.rotateAround](Object#methods)
    * [Object.copy](Object#methods)
    * [Object.clone](Object#methods)
* [Circle](Circle)
    * [constructor](Circle#constructor)
    * [Circle.clone](Circle#methods)
* [Ellipse](Ellipse)
    * [constructor](Ellipse#constructor)
    * [Ellipse.clone](Ellipse#methods)
* [Rectangle](Rectangle)
    * [constructor](Rectangle#constructor)
    * [Rectangle.clone](Rectangle#methods)
* [PathShape](PathShape)
    * [constructor](PathShape#constructor)
    * [PathShape.clone](PathShape#methods)
* [Text](Text)
    * [constructor](Text#constructor)
    * [Text.clone](Text#methods)

#### [Managers](Managers)
* [CountManager](CountManager)
    * [constructor](CountManager#constructor)
    * [CountManager.tick](CountManager#methods)
* [AssetManager](AssetManager)
    * [constructor](AssetManager#constructor)
    * [AssetManager.loadImages](AssetManager#methods)


#### [Modules](Modules)
* [Keyboard](Keyboard)
    * [constructor](Keyboard#constructor)