```
ASyncIterator[] {

  each(callback, options)
  reverseEach(callback, options)

}
```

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