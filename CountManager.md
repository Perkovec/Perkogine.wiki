> [Wiki](Home) &#9656; [API Reference](API-Reference) &#9656; [Managers](Managers) &#9656; CountManager

Simple counter manager.

#### Example
```javascript
var times = [];
var timer;
var countManager = new Perkogine.CountManager(10, function() {
    clearInterval(timer);
    console.log(times);});

timer = setInterval(function() {
    times.push((new Date()).getTime());
    countManager.tick();
}, 200);

```

#### Constructor
Perkogine.CountManager( [count]():``number``, [callback]():``function`` )

#### Properties
.[count]()

.[callback]()

.[current]()

#### Methods

.[tick]() ( )
