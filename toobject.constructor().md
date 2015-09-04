> The default constructor for all [`newtype`](newtype) objects of any type

## Syntax

```lua
-- standard call
instance = coercer(...) -- new instance or `nil`

-- method invocation
instance = coercer:constructor(...)

-- generic library function
instance = toobject.constructor(coercer, ...)
```

### Parameters

* `coercer`

 The coercer associated with the type of object you wish to create, eg. `topoint` or `toarray`

* `...`

 Any other parameters will be either routed to the `coercer:setup(...)` method (or supertype method of same name, if it exists), otherwise they will be ignored.

### Returns

Either a new object `instance` or `nil`; see [Description](toobject.constructor()#description) for verbose details.

_Note: If `constructor()` is invoked from a different coercer (eg. `topoint()`) then the `instance` will be of that type instead (eg. inherit the `point` library)._

### Examples

```lua
o1 = toobject() --> object:constructor()
-- equivalent to:
o2 = toobject:constructor()
-- also equivalent to:
o2 = toobject.constructor(toobject)

-- inherited by subtype coercers, eg: `topoint`...
point, topoint = newtype 'point'

p1 = topoint() --> object:constructor() --> topoint:setup(...)

p2 = topoint(3,5) --> object:constructor(...) --> topoint:setup(...)
-- equivalent to:
p3 = topoint:constructor(3,5)
-- also equivalent to:
p4 = toobject.constructor(topoint,3,5)
```

## Description

`toobject:constructor()` is the default object constructor which is inherited by all other [`newtype`](newtype)-based `coercers` that do not define (or inherit) an alternate `constructor()` method.

In the common use case, the `toobject:constructor()` method is not called directly; usually the `coercer` is called directly, eg. `toobject()` or `topoint()` - this is merely syntactic sugar for `coercer:constructor()`. The inheritance chain will be searched until a `constructor()` method is found (usually at the end of the chain, eg. `toobject:constructor()`) at which point the method will be called.

The construction process is as follows (tl;dr [source code](toobject.constructor()#default-constructor)):

The `constructor()` then checks the inheritance chain of `coercer` to see it it has a `setup()` method. If found, the `setup()` method is called. Any parameters sent to the `constructor(...)` are passed through to `setup(...)`.

* The `setup()` method is then responsible for creating an empty table (the basis of the `instance`), initialising its contents if applicable, and then returning that table to the calling `constructor()`.

* If `setup()` returns a falsey value (`nil` or `false`) the `constructor()` will terminate and return `nil` to the calling script. 

* If no `setup()` method was found, the `constructor()` will create its own empty table to use as the basis of the `instance`.

The `constructor()` will then add an `_id` property to the `instance`. The value of `_id` is set to a string representing the internal hash of the `instance` table. This is used by the default `__tostring()` event handler found in the `object` library (`object.__tostring()`).

Finally, the `constructor()` sets the metatable of the `instance` to the type library associated with the `coercer` which invoked the `constructor()` and the `instance` is then returned to the calling script.

## Overriding

You can override `object:constructor()` with your own method and the changes will be applied to all other coercers, but it's better to update subtype coercers instead as that will limit the potential side-effects.

For example, if you are constructing lots of `point` objects, you might decide to give `topoint()` a streamlined `constructor()`...

```lua
function topoint:constructor( x, y )
  -- inline topoint:setup()
  local instance = {
    x = x or 0,
    y = y or 0
  }

  -- we're still defaulting to object.__tostring() so need _id
  instance._id = tostring( instance ):sub( 8 )

  -- set the metatable and return the instance
  return setmetatable( instance, self.type )
end
```

_Note: By inlining `topoint:setup()` in `topoint:constructor()` we've prevented any subtypes from leveraging `topoint:setup()` in their own `setup()` or `constructor()` methods (which might [prove beneficial](Example-–-Enhanced-type-coercion#but-wait))._

### Default constructor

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