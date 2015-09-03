> An small (~70 loc) class library that's easy to use, fast and flexible. Supports custom constructors, setup and teardown, mixins, multi-level inheritance, states...

_Installation instructions are at the bottom of this page. This library was inspired by [classic](https://github.com/rxi/classic), [30log](https://github.com/Yonaba/30log), [middleclass](https://github.com/kikito/middleclass) and [many others](http://lua-users.org/wiki/ObjectOrientedProgramming)._

### Creating a class

```lua
class = require 'blua.underclass'

Point, point = class 'Point'

print( Point.class == point ) -- true
```

When you create a class, two objects will be returned:

* **Interface** -- constructor and static methods/properties
* **Library** -- instance method/properties

```lua
print( Point ) -- 'Point interface'
print( point ) -- 'point library'
```

_As a convention the interface name, like the class name, should be CamelCase. The library name should be lowercase._

### Creating an instance

```lua
p = Point() -- calling the interface creates an instance

print( p.isObject ) -- true
print( p.isPoint ) -- true
print( p._id ) -- '0x1db67a0'
print( p ) -- 'point 0x1db67a'
```

The number `0x1db67a0` will be unique for each instance (it's actually the hash of the instance table like what you'd get from dong `print( {} )`).

### Instance setup

Whenever an instance is created, underclass checks to see if there's a `setup()` method on the class interface. If found, it will be called with any parameters that were used on the class constructor.

```lua
function Point:setup( x, y )
  -- self == instance
  self.x = x or 0
  self.y = y or 0
end

p = Point( 3, 5 )
d = Point( 10, 20 )

print(p.x, p.y) -- 3  5
print(d.x, d.y) -- 10  20

type(p.setup) -- nil; interface methods don't propagate to instances
```

_Note: If required you can also implement a `teardown()` function with a few [extra steps](Underclass-(advanced)#instance-teardown)._

### Instance methods/properties

Defining instance methods and properties is trivial - just add them to the class library:

```lua
function point:display()
  print( ('(%i, %i)'):format( self.x, self.y ) )
end

p = Point( 5, 3 )

p:display() -- '(5, 3)'
```

_Note the use of colon notation when defining the `say()` function (to give it a `self` argument)  and calling it (to pass in `self` parameter)._

You can define event metamethods the same way, for example let's override `__tostring()`:

```lua
print( p ) -- point 0x1db67a0

function point:__tostring()
   return self:display()
end

print( p ) -- '(5, 3)'
```

_Note: Be careful when overriding the `__index()` metamethod, for more details see the [advanced tutorial](Underclass-(advanced))._

### Mixins

```lua
Point.implement( mixin )

Point.implement{
  -- table contents used as mixin
}
```