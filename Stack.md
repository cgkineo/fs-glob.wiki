```
Stack {

  each(callback, options)
  reverseEach(callback, options)

}
```

```
Stack {

  each(callback, {
          sync(false)
       })

  reverseEach(callback, {
          sync(false)
       })

}
```

```
Stack {

  each(function (item, next) {
          
           next({
               remove:true,
               stop:true
           });
       
       })

  reverseEach(function (item, next) {
          
           next({
               remove:true,
               stop:true
           });
       
       })


}
```