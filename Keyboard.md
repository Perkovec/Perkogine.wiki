> [Wiki](Home) &#9656; [API Reference](API-Reference) &#9656; [Modules](Modules) &#9656; Keyboard

Handling keyboard keys up/down.

#### Example
```javascript
var keyboard = new Perkogine.Keyboard(window);

function update() {
    requestAnimationFrame(update);
    if (keyboard.keys[Perkogine.Keys.Space]) {
        console.log('Space pressed');
    }
}
update();
```

#### Constructor
Perkogine.Keyboard()

#### Static
Perkogine.Keys

#### Properties
.[keys]()