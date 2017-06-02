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

Promise:fsg.play()
Promise:fsg.pause()
Promise:fsg.stop()

```
### Utility
```
fsg.posix
fsg.mkdir
fsg.abs
fsg..rel
fsg.home
fsg.cwd
fsg.norm
fsg.join
fsg.stat
```
### Shortcuts
```
Promise:fsg.stats(options)
Promise:fsg.collate(options)
Promise:fsg.copy(options)
Promise:fsg.delete(options)
Promise:fsg.watch(options, callback)

