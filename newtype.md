> Quickly create new table types with their own library, methods, properties, multi-level type inheritance and more...

_Installation instructions are at the bottom of this page. This library was inspired by [classic](https://github.com/rxi/classic), [lupy](https://github.com/uleelx/lupy), [30log](https://github.com/Yonaba/30log), [middleclass](https://github.com/kikito/middleclass) and [many others](http://lua-users.org/wiki/ObjectOrientedProgramming)._

### Creating a type

```lua
newtype = require 'blua.newtype'

point, topoint = newtype 'point'
```

When you create a new type you get two things:

* **library** -- a library where you store methods and properties relating to your type
* **coercer** -- a function that creates new objects of your type or converts existing ones to your type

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

We'll look at more advanced `setup()` examples later.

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

point.display(p) -- '(5, 3)'

p:display() -- '(5, 3)'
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

```
print( type(p) ) -- 'table 0x1db67a' (we'll fix this shortly...)
```

Let's fix that...

```
_G.type = newtype.type

print( type(p) ) -- 'table 0x1db67a' (uh, wat?)

print( type(p, true) ) -- 'point' (ahhh...)
```

By default the new `type()` function returns the normal Lua type - this ensures compatibility with other libraries, and there's also scenarios where knowing the Lua type is vital...

### Improved setup

> We'll look at more advanced `setup()` examples later.

Now is later.

```lua
function topoint:setup( x, y )
  local lx, tx, ty = type(x), type(x, true), type(y, true)

  if tx == 'point' then
    return x

  elseif (tx == ty) and (lx == 'number' or lx == 'nil') then
    return {
      x = x or point.default.x, -- defaults we defined earlier
      y = y or point.default.y
    }

  elseif lx == 'table' then

    if #x == 2 then
      x, y = tonumber(x[1]), tonumber(x[2])
      if not x or not y then return nil end
      return { x = x, y = y}

    else if x.x and x.y then
      x, y = tonumber(x.x), tonumber(x.y)
      if not x or not y then return nil end
      return { x = x, y = y}

    end

  end

end
```

Well, that escalated quickly. Let's see what we can do now...

```lua
p = topoint(3, 5)
print( p ) -- (3, 5)
print( topoint( p ) ) -- (3, 5)

print( topoint() ) -- (1, 1)

point.default.y = 3
print( topoint() ) -- (1, 3)

print( topoint{ x = 2, y = 9 } ) -- (2, 9)
print( topoint{ x = 'a', y = 'b' } ) -- nil
print( topoint{ a = 2, b = 9 } ) -- nil

t = {4, 5}
print( topoint(t) -- (4, 5)

foo, bar = {4, 5, 6}, {'a', 'b'}
print( topoint(foo) ) -- nil
print( topoint(bar) ) -- nil

print( topoint(1, 'fish') ) -- nil
print( topoint('fish') ) -- nil
```