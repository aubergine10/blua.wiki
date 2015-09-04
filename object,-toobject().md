## object

As the base for all `newclass` libraries, any changes you make to the `object` library can have far reaching effects. A good case for updating the library would be to add de/serialisation methods to provide a persistence layer for all `newclass` objects.

By default the `object` library provides the following functionality:

### Methods

* [`object:has()`]() -- check if an object has a table
* [`object:is()`](newtype#introspection) -- check type of an object

### Meta events

* [`object.__tostring()`]() -- eg. tostring(mypointob) --> 'point 0x1db67a' 

## toobject()

Coerces something in to an `object` type - not sure why you would ever want to do this, as objects are pretty much useless.

Similar to the `object` library, `toobject()` is the base for all other `newclass` coercers. Anything you add, change or remove will be reflected in those coercers.

* [`toobject:bake()`]() -- bake supertype features in to your type (use with care!)
* [`toobject:constructor()`](toobject.constructor) -- default constructor method for all types