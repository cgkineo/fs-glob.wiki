This class represents a file system location.
```
Stat {

  constructor([location]), // Create and update if location not undefined

  update([options]), // Fetch or update the file system properties of location

  birthtime, // default: null, utc timestamp
  ctime, // default: null, utc timestamp
  mtime, // default: null, utc timestamp
  Integer:size, // default: null, integer
  isDir, // default: false, boolean
  isFile, // default: false, boolean
  exists, // default: false, boolean

  getChildren([options]), // Fetch or update the children of location

  Array[Stat]:children, // default: null

  clone([cloneHash]) // Clone object, lookup and add to hash if available

}
```
### Options
```
Stat {

  update({
      update: undefined,
      timestamp: undefined,
      age: undefined
  })

  getChildren({
      update: undefined,
      timestamp: undefined,
      age: undefined
  })

}
```