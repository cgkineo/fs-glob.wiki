```
  globs = [ "**", ".*", "*/*.json" ];
  globs = "**";

  location = "./";
  pwd = "/home/user/project/";

  to = "./";
  on = "/collateOnFragment/";

```
```
Globs[] {

  constructor( options )
  constructor( globs, [location], [pwd] )

  add(globs)
  remove(globs)
  update()

  MATCH:match(location)

  Promise:stats([options])

  Promise:copy([options])
  Promise:copy(to, [options])

  Promise:collate([options])
  Promise:collate(on, to, [options])

  Promise:delete([options]);

  Watch:watch(callback, [options])

  play([callback])
  pause([callback])
  stop([callback])

}
```

```
Globs[] {

  constructor({
            globs,
            location("./"),
            pwd(process.cwd)
        })

  Promise:stats({
            files(true),
            dirs(true),
            includeParentDirs(false)
        })

  Promise:copy({
            to,
            overwriteOlder(true),
            overwriteSame(false),
            overwriteNewer(false),
            force(false),
            files(true), 
            dirs(true),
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
            includeParentDirs(true)
        })

  Promise:delete({
            files(true),
            dirs(true),
            includeParentDirs(false)
        })

  Watch:watch(callback, {
            files(true),
            dirs(true),
            includeParentDirs(false),
            interval(2000)
        })

}
```