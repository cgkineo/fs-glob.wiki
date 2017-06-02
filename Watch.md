```
Watch {

  constructor(Globs:globs, options)

  attach()
  change()
  trigger()
  cancel()
  pause()
  play()
  detach()
  destroy()

}
```
### Inputs
```
  globs = Globs
```
### Options
```
Watch {

  constructor({
            files(true),
            dirs(true),
            includeParentDirs(false),
            interval(2000)
        })

}
```