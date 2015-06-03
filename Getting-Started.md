Firstly, you have to set your settings in the _DisqusSettings.swift_ file. They are all needed for a good functioning.

Then, you just have to use the shared manager:
```
let disqusManager = DisqusManager.sharedManager()
```

But you can also instantiate your own class:
```
let disqusManager = DisqusManager()
```

Then, you can use all the functions available.