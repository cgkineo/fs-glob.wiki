This class is the foundation of the Stats and Watches classes, it is also used in the Globs class. It is an extension of Array to allow for the asynchronous forward and backward iteration
```
ASyncIterator[] {

  each(callback, options),
  reverseEach(callback, options)

}
```
### Options
```
ASyncIterator[] {

  each(callback, {
    sync: false
  }),

  reverseEach(callback, {
    sync: false
  })

}
```
### Example
```
ASyncIterator[] {

  each(function (item, next) {
    
     next({
         remove: false // set to true to remove item from list
     });

  }),

  reverseEach(function (item, next) {
    
     next({
         remove: false // set to true to remove item from list
     });

  })


}
```