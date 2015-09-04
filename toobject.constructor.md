> The default constructor for all [`newtype`](newtype) objects of any type

## Usage

```lua
o = toobject() --> object:constructor()

point, topoint = newtype 'point'

p1 = topoint() --> object:constructor()

p2 = topoint(3,5) --> object:constructor(3,5)
-- equivalent to:
p3 = topoint.constructor(topoint,3,5)
-- also equivalent to:
p4 = toobject.constructor(topoint,3,5)
```

## Overriding

You can override `object:constructor()` with your own method and the changes will be applied to all other coercers, but it's better to update subtype coercers to limit the potential side-effects.

For example, if you are constructing lots of `point` objects, you might decide to give `topoint()` it's own, faster `constructor()`...

```lua
function topoint:constructor( x, y )
  local o = {
    x = x or 0,
    y = y or 0
  }
  o._id = tostring( o ):sub( 8 ) -- used by `object:__tostring()`

  return setmetatable( o, self.type )
end
```

_Note: By inlining `topoint:setup()` in `topoint:constructor()` we've prevented any subtypes from leveraging `topoint:setup()` in their own `setup()` or `constructor()` methods._

For reference, here is the default constructor:

```lua
function toobject:constructor( ... )
  local instance
  
  if self.setup then -- self == to<myclass>
    instance = self:setup( ... )
    if not instance then return nil end
  else
    instance = {}
  end

  instance._id = tostring( instance ):sub( 8 )

  return setmetatable( instance, self.type )
end
```