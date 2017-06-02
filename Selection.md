```javascript
Globs {

  constructor( globs, location, pwd )
  constructor({

    globs,
    location,
    pwd

  })

  add(globs)
  remove(globs)
  update()

  MATCH_TYPE:match(location)

  Promise:stats(options)
  Promise:copy(to, options)
  Promise:copy(options)
  Promise:collate(on, to, options)
  Promise:collate(options)
  Promise:delete(options)

  Watch:watch(callback, options)
  play(callback)
  pause(callback)
  stop(callback)

}
```
