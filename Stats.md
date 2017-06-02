A collection of ``Stat`` objects created by ``Globs.stats`` and related functions.
```
ASyncIterator:Stats[] {

  constructor(Globs:globs, options)

  Array[Value]:pluck(attr) // Create an array of values
  ASyncIterator:Stats[]:filter(at, by) // Create a Stats of filtered
  ASyncIterator:Stats[]:filter(by) // Create a Stats of filtered

  clone() // Clone items and their children
  update([options]) // Update items and their children

  // Copy items to location
  Promise:copy(to, [options])
  Promise:copy([options])

  // Collate items to location on location fragment
  Promise:collate(on, to, [options])
  Promise:collate([options])

  // Delete items
  Promise:delete()

}
```
### Inputs
```
  globs = Globs

  attr = "attributeName" || function(item, index) { return value; }

  at = "attributeName"
  by = "attributeName" || function(item, index) { return true; } || { "attrName": value }

```
### Options
```
ASyncIterator:Stats[] {

  update({
      force(undefined),
      timestamp(undefined),
      age(undefined)
  })

  Promise:copy({
      on,
      overwriteOlder(true),
      overwriteSame(false),
      overwriteNewer(false),
      force(false),
      files(true), 
      dirs(true),
      sync(false),
      syncCopy(false),
      includeParentDirs(true)
  })

  Promise:collate({
      on,
      to,
      overwriteOlder(true),
      overwriteSame(false),
      overwriteNewer(false),
      force(false),
      files(true),
      dirs(true),
      sync(false),
      syncCopy(false),
      includeParentDirs(true)
  })

}
```