This class is only ever a singleton which is accessed via the root API.

```
Watches[] { // Extends ASyncIterator

  register(Globs:globs, options), // Create and start a Watch object, returns a Watch object

  pause(Globs:globs), // Pause Watch on instance
  pause(Watch:watch), // Pause Watch instance
  play(Globs:globs), // Restart Watch on instance
  play(Watch:watch), // Restart Watch instance

  unregister(Globs:globs), // Unregister Watch on instance
  unregister(Watch:watch) // Unregister Watch instance

}
```