### Make a globs collection
```javascript
var fsg = require("fs-glob");

var gcol = fsg({
    globs: "**",
    location: "./src"
});
```

### Get file stats at location
```javascript
var fsg = require("fs-glob");

var gcol = fsg({
    globs: "**",
    location: "./src"
});

gcol.stats().then(function(stats) {
    console.log(stats);
});

// or

fsg.stats({
    globs: "**",
    location: "./src"
}).then(function(stats) {
    console.log(stats);
});

```

### Watch a src folder
```javascript
var fsg = require("fs-glob");

var gcol = fsg({
    globs: "**",
    location: "./src"
});

gcol.watch(function(changes) {
    console.log(changes);
});

// or

fsg.watch({
    globs: "**",
    location: "./src"
}, function(changes) {
    console.log(changes);
});
```

### Move a folder
```javascript
var fsg = require("fs-glob");

var gcol = fsg({
    globs: "**",
    location: "./src"
});

gcol.move("./new_place").then(function(moved) {
    console.log(moved);
});

// or

fsg.move({
    to: "./new_place",
    globs: "**",
    location: "./src"
}).then(function(moved) {
    console.log(moved);
});
```