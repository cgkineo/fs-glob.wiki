This class is a collection of [minimatch](https://github.com/isaacs/minimatch) globs. When ``update``, ``add`` or ``remove`` is called, the instance will turn the currently stored minimatch globs into a series of [RegExp](https://developer.mozilla.org/en/docs/Web/JavaScript/Guide/Regular_Expressions) objects to be used by the ``match`` function to test locations.
You can use the ``Globs`` instance to return (``stats``), ``copy``, ``collate``, ``delete`` or ``watch`` the files and folders represented by the minimatch globs and ``location`` stored on the instance.
```
Globs[] {

  constructor( options ),
  constructor( globs, [location], [pwd] ),

  stat, // A Stat object created from the location & pwd values
  location, // The absolute location from the location & pwd values

  add(globs), // Add globs to instance and update
  remove(globs), // Remove globs from instance and update
  update(), // Turn globs added to instance into RegExp objects

  match(location), // Return the MATCH value for the location
  
  // Return the Stats object for the globs + location
  stats([options]), // returns Promise  

  // Move the globs at location to location
  move([options]), // returns Promise  
  move(to, [options]), // returns Promise  

  // Copy the globs at location to location
  copy([options]), // returns Promise  
  copy(to, [options]), // returns Promise  

  // Collate the globs at location, to location, on location fragment
  collate([options]), // returns Promise  
  collate(on, to, [options]), // returns Promise  

  // Delete the globs at location
  delete([options]), // returns Promise   
  
  // Watch the globs at location
  watch(callback, [options]), // returns a Watch object  

  // Play pause and stop the watches or watch on the instance
  play([callback]),
  pause([callback]),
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
  }),

  walk({
      cancel: false, // Allows walk to be cancelled
      files: true, // Return file Stat objects
      dirs: true, // Return directory Stat objects
      includeParentDirs: false // Return file parent Stat objects
  }), // returns Promise  

  stats({
      cancel: false, 
      files: true,
      dirs: true,
      includeParentDirs: false
  }), // returns Promise  

  move({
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
  }), // returns Promise  

  copy({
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
  }), // returns Promise  

  collate({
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
  }), // returns Promise  

  delete({
      files: true,
      dirs: true,
      includeParentDirs: false
  }), // returns Promise  

  watch(callback, {
      files: true,
      dirs: true,
      includeParentDirs: false,
      interval: 2000
  }) // returns a Watch object  

}
```
### Promises
```
Globs[] {

  walk().then(function(Stats:walked) {

  }),

  stats().then(function(Stats:stats) {

  }),

  move().then(function(Stats:copied) {

  }),

  copy().then(function(Stats:copied) {

  }),

  collate().then(function(Stats:collated) {

  }),

  delete().then(function(Stats:deleted) {

  }),

  watch(function(Stats:changes) {

  })

}
```