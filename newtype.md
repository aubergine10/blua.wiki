> Quickly create new table types with their own library, methods, properties, multi-level type inheritance and more...

_Installation instructions are at the bottom of this page. This library was inspired by [classic](https://github.com/rxi/classic), [lupy](https://github.com/uleelx/lupy), [loonar](https://github.com/speedmax/loonar), [30log](https://github.com/Yonaba/30log), [middleclass](https://github.com/kikito/middleclass) and [many others](http://lua-users.org/wiki/ObjectOrientedProgramming)._

### Creating a type

```lua
newtype = require 'blua.newtype'

point, topoint = newtype 'point' -- create a new `point` type
```

When you create a new type you get two things:

* **library** -- a library where you store methods and properties relating to your type
 * _Instances inherit the library, allowing functions to be used as method calls_
* **coercer** -- creates new instances and/or coerces existing objects to your type
 * _You can also store static methods and properties on the coercer if desired_

```lua
print( point ) -- 'point library'
print( topoint ) -- 'point coercer'
```

### Creating an instance

```lua
p = topoint() -- returns a new empty point instance

print( p:is'point' ) -- true
print( p ) -- 'point 0x1db67a'

print( type(p) ) -- 'table 0x1db67a' (we'll fix this in a moment...)
```

The number `0x1db67a0` will be unique for each object (it's actually the hash of the instance, similar to what you'd get from dong `print( {} )`).

### Object setup

If there's a `setup()` method on the coercer, that will be used to create the new instance...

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

For a more advanced example see [coercion example](Example – Enhanced-type-coercion).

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
print( type(p) ) -- 'table 0x1db67a' (we'll fix this in a moment...)
```

Let's fix that...

```lua
_G.type = newtype.type

print( type(p) ) -- 'table 0x1db67a' (uh, wat?)

print( type(p, true) ) -- 'point' (ahhh...)
```

By default the new `type()` function returns the normal Lua type - this ensures compatibility with other libraries.

### Subtypes and inheritance

Let's make a new `rect` type that's a subtype of `point`:

```lua
rect, torect = newtype 'rect < point'

r = torect()
print( type(r, true) ) -- 'rect'
```

If desired, you can optionally add hyphens after the arrow (purely aesthetic)...

```lua
rect, torect = newtype 'rect <-- point'

-- does exactly same as:
rect, torect = newtype 'rect < point'
```

Our `rect` inherits the features of `point` (and `torect` inherits features of `topoint`)...

```lua
print( r ) -- (0, 0)
print( r.w, r.h ) -- nil  nill
```

...but because we've added new `w` and `h` properties that `point` doesn't know about, we'll have to override some of those features.

Let's start with the coercer's `setup()` method:

```lua
function torect:setup(x, y, w, h)
  local obj = topoint:setup( x, y ) -- setup `point` properties
  obj.w, obj.h = w or 0, h or 0 -- add the `rect` properties
  return obj
end

r = torect()
print( r ) -- '(0, 0)'
print( r.w, r.h ) -- 0  0
```

When a method is overridden, it prevents the supertype method of the same name being called, so we added it back by calling `topoint:setup( x, y )` within `rect:setup()`.

Now let's update the `display()` method:

```lua
function rect:display()
  local pos  = point.display(self) -- (x, y)
  local size = ('[%i x %i]'):format( self.w, self.h ) -- [w x h]
  return pos .. size
end

print( r ) -- '(0, 0)[0 x 0]'

r = torect( 1, 2, 3, 4 )
print( r ) -- '(1, 2)[3 x 4]'
```

### Introspection

We've already seen a couple of ways to do introspection...

```lua
p = topoint()
r = torect()

print( p:is'point' ) -- true
print( type( r, true ) ) -- 'rect'
```

The `is` method is quite flexible. For example, if we treat it as a property we can quickly check if `something` is likely to be a `newtype`-based object:

```lua
if something.is then -- `something` almost certainly a `newtype`

-- 100% certain...
if something.is and something.is.newtype then -- definitely a `newtype`
```

You can also `tostring()` it, like this:

```lua
mypoint = topoint()

print( tostring( mypoint.is ) ) -- 'point'
```

When calling it as a method there are three different syntaxes, the first of which simply returns the `newtype` of the object...

```lua
print( p:is() ) -- 'point'

-- equivalent to:
print( type( p, true ) ) -- 'point'
```

The second syntax, which we've already seen, does an equality check between the specified type and the actual type:

```lua
print( p:is'point' ) -- true

-- equivalent to:
print( type( p, true ) == 'point' ) -- true
```

Note that this syntax doesn't check inheritance:

```lua
print( r:is'point' ) -- false
print( r:is'rect' ) -- true
```

The third syntax does check inheritance, simply pass in a reference to the type library:

```lua
print( p:is(point) ) -- true
print( p:is(rect ) ) -- false

print( r:is(point) ) -- true
print( r:is(rect ) ) -- true
```