This class represents a file system location.
```
Stat {

  constructor([location]) // Create and update if location not undefined

  update([options]) // Fetch or update the file system properties of location

  Timestamp:birthtime(null)
  Timestamp:ctime(null)
  Timestamp:mtime(null)
  Integer:size(null)
  Boolean:isDir(false)
  Boolean:isFile(false)
  Boolean:exists(false)

  getChildren([options]) // Fetch or update the children of location

  Array[Stat]:children(null)

  clone([cloneHash]) // Clone object, lookup and add to hash if available

}
```
### Options
```
Stat {

  update({
      force(undefined),
      timestamp(undefined),
      age(undefined)
  })

  getChildren({
      force(undefined),
      timestamp(undefined),
      age(undefined)
  })

}
```