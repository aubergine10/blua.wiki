> An OOP class library that's easy to use, fast and flexible. It provides support for custom constructors, setup and teardown, mixins, multi-level inheritance, states... 

_Installation instructions are at the bottom of this page. This library was inspired by [classic](https://github.com/rxi/classic), [30log](https://github.com/Yonaba/30log), [middleclass](https://github.com/kikito/middleclass) and [many others](http://lua-users.org/wiki/ObjectOrientedProgramming)._

### Creating a class

```lua
class = require 'blua_underclass'

Point, point = class 'Point'

print( Point.class == point ) -- true
```

When you create a class, two objects will be returned:

* **Interface** -- constructor and static methods/properties
* **Library** -- instance method/properties

```lua
print( Point ) -- 'Point class'
print( point ) -- 'point library'
```

_As a convention the interface name, like the class name, should be CamelCase. The library name should be lowercase._

### Creating an instance

```lua
p = Point() -- calling the interface creates an instance

print( p.isPoint() ) -- true

print( p ) -- point 0x1db67a0
```

Usually, you'll want to initialise new instances - just add an `initialise()` method to your class interface:

```lua
function Point:initialise( x, y )
  self.x = x or 0
  self.y = y or 0
end

p = Point( 3, 5 )
d = Point( 10, 20 )

print(p.x, p.y) -- 3  5
print(d.x, d.y) -- 10  20

type(p.initialise) -- nil; interface methods don't propagate to instances
```



### Mixins

```lua
Point.implement( mixin )

Point.implement{
  -- table contents used as mixin
}
```

### Instance structure

Class functionality and inheritance is implemented by chaining metatables and, in some circumstances, redirecting the `__index` metamethods (on the `Data` table). This results in blisteringly fast performance as it avoids functional index gates.

The inheritance structure of an instance is depicted in the diagram below:

![instance structure](./blua_class.png)

The `Data` table is unique to the instance. This can be used to store instance-specific metadata, metaevent handlers, etc. It can also be used to route the inheritance chain through `State` tables. By redirecting the `Data` table `__index` metamethod to either the `State` or `Class` table, it can be effectively bypassed, hiding its contents from normal key lookups.

`State` tables allow temporary functionality overlays to be applied to the class instance. For example, the [`Array` class](https://github.com/aubergine10/blua/wiki/Array) can be made read-only by applying the imaginatively named `readonly` state table. This masks the mutator methods on the array class, preventing them from being used.

The `Class` table is your class library.

### Bake

If maximum performance is required, you can `bake()` your class library.

```lua
MyClass.bake()
```

But be warned: Like a cake, once you bake you can't turn back. Mmmm, cake.

Baking is a bit like flattening the class hierarchy, without actually flattening it. It scans the super-chain and adds any missing items to your class library. If a superclass item is subsequently updated, the changes will not propagate to your class library (because that item now exists in your class library, masking the superclass item of the same name).

The super-chain remains intact, as does the metatable hierarchy. Any _new_ items added on the super-chain will therefore be accessible, so long as there isn't an item on your class library with the same name. You can optionally do another `bake()` to seal in the new ingredients.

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