### Import API
```
var fsg = require("fs-glob")
```
### Globs Collections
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
fsg.posix(location) // Convert Windows slashes to Unix slashes \ to /
fsg.mkdir(location, relativeToLocation) // Recursive make directory
fsg.abs(location, relativeToLocation) // Convert location to absolute
fsg.rel(location, relativeToLocation) // Convert location to relative
fsg.home() // Get user's home location
fsg.cwd() // Get current working directory
fsg.norm(location) // Perform fsg.posix and path.posix.normalize on location
fsg.join(location, location, ...) // Short for path.posix.join
fsg.stat(location, options) // Fetch and cache Stat object for location, if exists perform Stat.update(options)
```
### Shortcuts
```
Promise:fsg.stats(options) // Globs(options).stats(options)
Promise:fsg.collate(options) // Globs(options).collate(options)
Promise:fsg.copy(options) // Globs(options).copy(options)
Promise:fsg.delete(options) // Globs(options).delete(options)
Promise:fsg.watch(options, callback) // Globs(options).watch(callback, options)

