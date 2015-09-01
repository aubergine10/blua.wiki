
```lua
Object = require 'blua_class'.Object

local MyClass, myclass = Object:extend( 'MyClass' )

myclass.foo = 'bar'

local myInst = MyClass()

print( myInst.foo ) -- 'bar'
```

## Mixins

```lua
MyClass.implement( mixin )

MyClass.implement{
  -- table contents used as mixin
}
```