> The `object` type (consisting of an `object` library and a `toobject` coercer) is the default _supertype_ for all new types created with [`newtype`](newtype). 

## object

The `object` library provides a small selection of common functions and events which can be used or overridden on new types that inherit it.

As the basis for all new types, altering the `object` library itself is generally _not_ recommended. One example of where alterations might prove beneficial is to add de/serialisation methods to facilitate a persistence layer.

By default the `object` library provides the following functionality:

### Methods

* [`object:has()`]() -- check if an instance has an own property
* [`object:is()`](newtype#introspection) -- introspect an instance to determine type and inheritance

### Meta events

* [`object.__tostring()`]() -- eg. `tostring(myPointInstance)` --> 'point 0x1db67a'

## toobject()

Coerces a `table` instance in to an `object` instance.

The `toobject` coercer provides a small selection of common functions and events which can be used or overridden on new types that inherit it.

As the basis for all new types, altering the `object` library itself is generally _not_ recommended. One example of where alterations might prove beneficial is to add de/serialisation methods to facilitate a persistence layer.

By default the `object` library provides the following functionality:

Similar to the `object` library, `toobject()` is the base for all other `newclass` coercers. Anything you add, change or remove will be reflected in those coercers.

* [`toobject:bake()`]() -- bake supertype features in to your type (use with care!)
* [`toobject:constructor()`](toobject.constructor) -- default constructor method for all types