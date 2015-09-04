## object

As the base for all `newclass` libraries, any changes you make to the `object` library can have far reaching effects. A good case for updating the library would be to add de/serialisation methods to provide a persistence layer for all `newclass` objects.

By default the `object` library provides the following functionality:

### Methods

* [`object:is()`](newtype#introspection)

### Meta events

* `object.__tostring()`

## toobject()

Coerces something in to an `object` type - not sure why you would ever want to do this, as objects are pretty much useless.

Similar to the `object` library, `toobject()` is the base for all other `newclass` coercers. Anything you add, change or remove will be reflected in those coercers.

In particular the default object `constructor` can be found at `toobject.constructor` - for reference it's code is:

```lua
function toobject:constructor( ... )
  local instance
  
  if self.setup then -- self == to<myclass>
    instance = self.setup( ... )
    if not instance then return nil end
  else
    instance = {}
  end

  instance._id = tostring( instance ):sub( 8 )

  return setmetatable( instance, self.type )
end
```

You can override `object:constructor()` with your own method and the changes will be applied to all other coercers, but it's better to update subtype coercers to limit the potential side-effects.