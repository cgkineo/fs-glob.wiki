This class is a collection of [minimatch](https://github.com/isaacs/minimatch) globs. When ``update``, ``add`` or ``remove`` is called, the instance will turn the currently stored minimatch globs into a series of [RegExp](https://developer.mozilla.org/en/docs/Web/JavaScript/Guide/Regular_Expressions) objects to be used by the ``match`` function to test locations.
You can use the ``Globs`` instance to return (``stats``), ``copy``, ``collate``, ``delete`` or ``watch`` the files and folders represented by the minimatch globs and ``location`` stored on the instance.
```
Globs[] {

  constructor( options )
  constructor( globs, [location], [pwd] )

  Stat:stat // A Stat object created from the location & pwd values
  location // The absolute location from the location & pwd values

  add(globs) // Add globs to instance and update
  remove(globs) // Remove globs from instance and update
  update() // Turn globs added to instance into RegExp objects

  MATCH:match(location) // Return the match value for the location
  
  // Return the Stats object for the globs + location
  Promise:stats([options]) 

  // Copy the globs at location to location
  Promise:copy([options])
  Promise:copy(to, [options])

  // Collate the globs at location, to location, on location fragment
  Promise:collate([options]) 
  Promise:collate(on, to, [options])

  // Delete the globs at location
  Promise:delete([options]) 
  
  // Watch the globs at location
  Watch:watch(callback, [options])

  // Play pause and stop the watches or watch on the instance
  play([callback])
  pause([callback])
  stop([callback])

}
```
### Inputs
```
  globs = [ "**", ".*", "*/*.json" ]
  globs = "**"

  location = "./"
  pwd = "/home/user/project/"

  to = "./"
  on = "/collateOnFragment/"

```
### Options
```
Globs[] {

  constructor({
      globs: ['**'],
      location: "./",
      pwd: process.cwd
  })

  Promise:walk({
      cancel: false, // Allows walk to be cancelled
      files: true, // Return file Stat objects
      dirs: true, // Return directory Stat objects
      includeParentDirs: false // Return file parent Stat objects
  })

  Promise:stats({
      cancel: false, 
      files: true,
      dirs: true,
      includeParentDirs: false
  })

  Promise:copy({
      to,
      cancel: false, 
      overwriteOlder: true,
      overwriteSame: false,
      overwriteNewer: false,
      force: false,
      files: true, 
      dirs: true,
      sync: false, // Synchronously iterate
      syncCopy: false, // Synchronously copy
      includeParentDirs: true
  })

  Promise:collate({
      on,
      to,
      cancel: false, 
      overwriteOlder: true,
      overwriteSame: false,
      overwriteNewer: false,
      force: false,
      files: true, 
      dirs: true,
      sync: false,
      syncCopy: false,
      includeParentDirs: true
  })

  Promise:delete({
      files: true,
      dirs: true,
      includeParentDirs: false
  })

  Watch:watch(callback, {
      files: true,
      dirs: true,
      includeParentDirs: false,
      interval: 2000
  })

}
```
### Promises
```
Globs[] {

  Promise:walk().then(function(Stats:walked) {

  })

  Promise:stats().then(function(Stats:stats) {

  })

  Promise:copy().then(function(Stats:copied) {

  })

  Promise:collate().then(function(Stats:collated) {

  })

  Promise:delete().then(function(Stats:deleted) {

  })

  Watch:watch(function(Stats:changes) {

  })

}
```