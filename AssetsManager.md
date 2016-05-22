> [Wiki](Home) &#9656; [API Reference](API-Reference) &#9656; [Managers](Managers) &#9656; AssetsManager

Manager for preloading game assets.

#### Example
```javascript
var assets = new Perkogine.AssetsManager();

assets.loadImages([
    { name: 'pattern', source: 'https://mdn.mozillademos.org/files/222/Canvas_createpattern.png' }
], initGame);

```

#### Constructor
Perkogine.AssetsManager()

#### Properties
.[assets]()

#### Methods

.[loadImages]() ( [links]():``array (object)``, [callback]():``function`` )
