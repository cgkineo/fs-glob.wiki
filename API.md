Welcome to the fs-glob wiki!

### Import API
```
var fsg = require("fs-glob")
```
### Glob Collections
```
Globs:fsg(globs, [location], [pwd])
Globs:fsg({
   globs: [
      "**",
      "*.json"
   ],
   location: "./",
   pwd: undefined
})
```
### Watches Singleton
```
Watches:fsg.watches

fsg.play()
fsg.pause()
fsg.stop()

```
### Utility
```
fsg.posix(location)
fsg.mkdir(location, relativeLocation)
fsg.abs(location, relativeLocation)
fsg.rel(location, relativeLocation)
fsg.home()
fsg.cwd()
fsg.norm(location)
fsg.join(location, location, ...)
fsg.stat(location, options);
```
### Shortcuts
```
Promise:fsg.stats(options)
Promise:fsg.collate(options)
Promise:fsg.copy(options)
Promise:fsg.delete(options)
Promise:fsg.watch(options, callback)

