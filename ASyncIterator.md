This abstract class is the foundation of the Stack, Stats and Watches classes. It allows for the asynchronous forward and backward iteration of arrays.
```
ASyncIterator[] {

  each(callback, options)
  reverseEach(callback, options)

}
```
### Options
```
ASyncIterator[] {

each(callback, {
    sync(false)
  })

  reverseEach(callback, {
    sync(false)
  })

}
```
### Example
```
ASyncIterator[] {

  each(function (item, next) {
    
     next({
         remove(false) // set to true to remove item from list
     });

  })

  reverseEach(function (item, next) {
    
     next({
         remove(false) // set to true to remove item from list
     });

  })


}
```