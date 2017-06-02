```
ASyncIterator:Stats[] {

  constructor(Globs:globs, options)

  Array[Value]:pluck(attr)
  ASyncIterator:Stats[]:filter(at, by)
  ASyncIterator:Stats[]:filter(by)

  clone()
  update([options])

  Promise:copy(to, [options])
  Promise:copy([options])
  Promise:collate(on, to, [options])
  Promise:collate([options])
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