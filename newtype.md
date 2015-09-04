> Quickly create new table types with their own library, methods, properties, multi-level type inheritance and more...

_Installation instructions are at the bottom of this page. This library was inspired by [classic](https://github.com/rxi/classic), [lupy](https://github.com/uleelx/lupy), [30log](https://github.com/Yonaba/30log), [middleclass](https://github.com/kikito/middleclass) and [many others](http://lua-users.org/wiki/ObjectOrientedProgramming)._

### Creating a type

```lua
newtype = require 'blua.newtype'

point, topoint = newtype 'point'
```

When you create a new type you get two things:

* **library** -- a library where you store methods and properties relating to your type
* **coercer** -- creates new objects and/or coerces existing objects to your type

```lua
print( point ) -- 'point library'
print( topoint ) -- 'point coercer'
```

### Creating an object

```lua
p = topoint() -- returns a new empty point object

print( p.ispoint ) -- true
print( p ) -- 'point 0x1db67a'

print( type(p) ) -- 'table 0x1db67a' (we'll fix this shortly...)
```

The number `0x1db67a0` will be unique for each object (it's actually the hash of the object, similar to what you'd get from dong `print( {} )`).

### Object setup

If there's a `setup()` method on the coercer, that will be used to create the new object...

```lua
function topoint:setup( x, y )
  return = {
    x = x or 0,
    y = y or 0
  }
end
```

Now you can do stuff like this...

```lua
d = topoint()
p = topoint( 3, 5 )
q = topoint( 10, 20 )

print( d.x, d.y ) -- 0  0
print( p.x, p.y ) -- 3  5
print( q.x, q.y ) -- 10  20
```

For a more extensive example see [coercion example](Example – Enhanced-type-coercion).

### Extending the library

Adding methods and properties to the library is trivial...

```lua
function point:display() -- methods use : instead of .
  print( ('(%i, %i)'):format( self.x, self.y ) )
end

point.default = {x = 1, y = 1} -- properties use . instead of :
```

Just like you can use functions in the [`string` library](http://lua-users.org/wiki/StringLibraryTutorial) on string objects, you can use the functions in your library on your objects...

```lua
p = topoint( 5, 3 )

-- colon notation
p:display() -- '(5, 3)'

-- dot notation
point.display(p) -- '(5, 3)'
```

You can also define event metamethods, for example let's add `__tostring()`:

```lua
print( p ) -- point 0x1db67a0

function point:__tostring()
   return self:display()
end

print( p ) -- '(5, 3)'
```

If you want to add an `__index()` metamethod, theres some [extra stuff]() you need to do.

### Getting the right type

Remember this?

```lua
print( type(p) ) -- 'table 0x1db67a' (we'll fix this shortly...)
```

Let's fix that...

```lua
_G.type = newtype.type

print( type(p) ) -- 'table 0x1db67a' (uh, wat?)

print( type(p, true) ) -- 'point' (ahhh...)
```

By default the new `type()` function returns the normal Lua type - this ensures compatibility with other libraries.

### Subtypes and ineritance

Let's make a new `rect` type that's a subtype of `point`:

```lua
rect, torect = newtype 'rect < point'

r = torect()
print( type(r, true) ) -- 'rect'
```

Objects of type `rect` will inherit the features of `point`...

```
print( r ) -- 'input:1: bad argument #1 to 'format' (number expected, got nil)'
```

Hmmm... We should probably `setup()` our `rect` first...

```lua
function torect:setup(x, y, w, h)
  -- self == torect
  local obj = topoint:setup( x, y ) -- setup `point` properties
  obj.w, obj.h = w or 0, h or 0 -- add the `rect` properties
  return obj
end

r = torect()
print( r ) -- '(0, 0)'
print( r.w, r.h ) -- 0  0
```

Nearly there. Our `rect` object inherited the `point:display()` method, but that doesn't know about the new `w` and `h` properties. Let's fix that by giving `rect` its own `display()` method...

```lua
function rect:display()
  local wh = ('[%i x %i]'):format( self.w, self.h )
  return point.display(self) .. wh
end

r = torect( 1, 2, 3, 4 )

print( r ) -- '(1, 2)[3 x 4]'
```