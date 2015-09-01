### Creating a class

```lua
class = require 'blua_underclass'

Point, point = class 'Point'

print( Point.class == point ) -- true
```

When you create a class, two objects will be returned:

* **Interface** -- constructor and static methods/properties
* **Library** -- instance method/properties

### Creating an instance

```lua
p = Point() -- calling the interface creates an instance

print( p.isPoint() ) -- true
```

Usually, you'll want to initialise new instances - just add an `initialise()` method to the interface:

```lua
function Point:initialise( x, y )
  self.x = x or 0
  self.y = y or 0
end

p = Point( 3, 5 )

print(p.x, p.y) -- 3  5
```



### Mixins

```lua
Point.implement( mixin )

Point.implement{
  -- table contents used as mixin
}
```

### Singleton pattern

Configuring a class as a singleton is trivial - just cache the first instance and return it whenever a new instance is made:

```lua
OnlyOne, onlyone = class 'OnlyOne'

do
    local singleton

    function OnlyOne:initialise()
      if singleton then return singleton end
      singleton = self
    end
end

one = OnlyOne()

two = OnlyOne()

print( one == two ) -- true
```