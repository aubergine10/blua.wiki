> The default constructor for all [`newtype`](newtype) objects of any type

## Syntax

```lua
-- standard call
instance = toobject(...) -- new instance or `nil`

-- inherited call
instance = topoint(...)

-- used as generic library function
instance = topoint(coercer, ...)
```

### Parameters

* `coercer` (when used as generic library function)

 When using `constructor()` as a generic library function (eg. `o2`, `p2`, `p3`, `p4` in the examples below) use dot notation and supply a reference to the type coercer (eg. `topoint`) as the first parameter.

* `...` (expression list)

 Any other parameters passed to the constructor will be either routed to the `to<type>:setup(...)` method (if it exists), otherwise they will be ignored.

### Returns

Either a new object `instance` or `nil`; see [Description](toobject.constructor()#description) for verbose details.

_Note: If `constructor()` is invoked from a different coercer (eg. `topoint()`) then the `instance` will be of that type instead (eg. inherit the `point` library)._

### Examples

```lua
o1 = toobject() --> object:constructor()
-- equivalent to:
o2 = toobject.constructor(toobject)

-- inherited by subtype coercers, eg: `topoint`...
point, topoint = newtype 'point'

p1 = topoint() --> object:constructor() --> topoint:setup(...)

p2 = topoint(3,5) --> object:constructor(...) --> topoint:setup(...)
-- equivalent to:
p3 = topoint.constructor(topoint,3,5)
-- also equivalent to:
p4 = toobject.constructor(topoint,3,5)
```

## Description

This is the default object constructor which is inherited by all other types that do not define (or inherit) an alternate constructor.

* If a `setup()` method is found on the coercer which triggers `constructor()`, or any of the coercers' supertypes, that `setup()` method will be used to create and initialise values of the `instance`
 * If the `setup()` method returns a falsey value (`nil` or `false`) construction will be aborted and the constructor will return `nil`
* If no `setup()` method exists, an empty table `{}` will form the basis of the `instance`
* The `instance` then receives an `_id` property which is the `instance` table hash in string format - this is used by `object.__tostring()`
* Finally, the metatable of the `instance` is set to the type library associated with the coercer that invoked `constructor()` and the `instance` is returned to the calling script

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
  
  if self.setup then -- self == to<mytype>
    instance = self:setup( ... )
    if not instance then return nil end
  else
    instance = {}
  end

  instance._id = tostring( instance ):sub( 8 )

  return setmetatable( instance, self.type )
end
```