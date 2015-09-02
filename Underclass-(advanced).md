> In addition to the basic features listed in the [main tutorial](Underclass), there's a bunch of other neat stuff you can do with underclass...

## Instance structure

Class functionality and inheritance is implemented by chaining metatables and, in some circumstances, redirecting the `__index` metamethods (on the `Data` table). This results in blisteringly fast performance as it avoids functional index gates.

The inheritance structure of an instance is depicted in the diagram below:

![instance structure](./blua_class.png)

The `data` table is unique to the instance. This can be used to store instance-specific metadata, metaevent handlers, etc. It can also be used to route the inheritance chain through `state` tables. By redirecting the `data` table `__index` metamethod to either the `state` or `class` table, it can be effectively bypassed, hiding its contents from normal key lookups.

`state` tables allow temporary functionality overlays to be applied to the class instance. For example, the [`Array` class](https://github.com/aubergine10/blua/wiki/Array) can be made read-only by applying the imaginatively named `readonly` state table. This masks the mutator methods on the array class, preventing them from being used.

The `class` table is your class library.

... TODO

### Bake

If maximum performance is required, you can `bake()` your class library.

```lua
Point.bake()
```

But be warned: Like a cake, once you bake you can't turn back. Mmmm, cake.

Baking is a bit like flattening the class hierarchy, without actually flattening it. It scans the super-chain and adds any missing items to your class library. If a superclass item is subsequently updated, the changes will not propagate to your class library (because that item now exists in your class library, masking the superclass item of the same name).

The super-chain remains intact, as does the metatable hierarchy. Any _new_ items added on the super-chain will therefore be accessible, so long as there isn't an item on your class library with the same name. You can optionally do another `bake()` to seal in the new ingredients.

### Custom constructors

When a class is created, it comes with a default instance `constructor()` that adheres to the design pattern employed by underclass. If desired, you can override that default `constructor()`.

For reference, here is the code for the default `constructor()`:

```lua
local function constructor( ... )
  -- self == Class interface
  local instance = {}
  local datatable = { _id = tostring(instance):sub(8) }
  datatable.data, datatable.__index = datatable, datatable
  setmetatable( datatable, self.class )
  setmetatable( instance , datatable  )
  return isFunction(self.setup) and self.setup(instance,...) or instance
end
```

Now, let's say you need ultra-fast `constructor()` performance and decide to put the it on a diet to make it leaner...

```lua
Point:constructor = function( x, y )
  return setmetatable( {x=x, y=y}, self.class )
end
```

_Note: Removing `_id` means that the default `__tostring()` metamethod on the base [Object](Object) class won't work. As such you'll need to add a custom `__tostring()` to your class library._

The resulting instances will look like this:

![instance structure](./lean_class.png)

Well, that escalated quickly. The new `constructor()` completely removes the `data` table from the inheritance chain (which in turn means you can't use `state` tables), instantly saving 3 lines of code, a table heap allocation and three function calls. It also inlines the [`setup()`](Underclass#instance-setup) function, removing another line of code and two function calls. It doesn't get much leaner than that!

### Singleton pattern

Configuring a class as a singleton is trivial - just cache the first instance and return it whenever a new instance is made:

```lua
OnlyOne, onlyone = class 'OnlyOne'

do
  local constructor, singleton = OnlyOne.constructor

  function OnlyOne:constructor(...)
    if singleton then return singleton end -- use cache
    -- or construct, cache & return new instance...
    singleton = constructor(self, ...)
    print 'There can be only one...'
    return singleton
  end
end

one = OnlyOne() -- 'There can be only one...'

two = OnlyOne()

print( one == two ) -- true
```

## Instance management

### Instance teardown

In addition to custom instance [`setup()`](Underclass#instance-setup), you can also implement a `teardown()` which will be called when an instance is destroyed:

```lua
Point, point = class 'Point'

-- define teardown on class interface
function Point:teardown( class )
  print( 'Goodbye '..tostring(self) ) -- self == instance
end

-- hook it to class library
point.__gc = Point:teardown

-- let's try it...

p = Point() -- create instance

p = nil -- Goodbye point 0x1db67a0
```

_Note: This only works on Lua 5.2 and above. If you need this functionality on Lua 5.1, you'll need to use a [`newproxy()`](http://stackoverflow.com/a/27433104/5240636) hack to trigger the `__gc` metamethod._

### Generics

### Proxy Interface

By default, the interface to your class contains everything required to completely wreck your class if used incorrectly. Should you need to prevent other scripts from doing silly things, but still allow them to create instances, you can make a proxy constructor as follows:

```lua
local PublicInterface = function( ... )
  return MyClass( ... )
end
```

The `PublicInterface` (or whatever you want to call it) can then be returned by your library to the calling script as a sharable constructor for your class.

A potential downside of this approach is that any script trying to create a subclass of your class will not have access to a real interface so the Object class will be as a default superclass should they try.