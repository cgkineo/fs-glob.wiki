This class is only ever a singleton which is accessed via the root API.

```
ASyncIterator:Watches[] {

  register(globs, options)

  play(globsOrWatch)
  pause(globsOrWatch)

  unregister(globsOrWatch)

}
```