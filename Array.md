> Very much under construction, just dumping info here at moment.

Stores and manipulates a series of values that are sequentially ordered by numeric indices (keys).

## Array class

### Properties

* `Array.isClass` -- `true`
* `Array.name` -- `'Array'`

### Methods

* `Array()` -- create a new array instance
* `Array:new()` -- create a new array instance
* `Array:extend()` -- create a new subclass
* `Array:extends()` -- check if array extends a superclass
* `Array:from()` -- create a new array from an array-like object
* `Array:implement()` -- implement a mixin
* `Array:implode()` -- create a new array from an expression list

### Events

* `__call()` -- see `Array()`
* `__tostring()` -- eg. `'Array (table: 0x0002cf70)'`

### Inheritance

* Table
* Object

## Array instances


### Properties

* `myArray.class` -- array library
* `myArray.state` -- state library
* `myArray.super` -- superclass library
* `myArray.isArray` -- `true`
* `myArray.isInstance` -- `true`
* `myArray.isObject` -- `true`
* `myArray.isTable` -- `true`

### Methods

_Note: The following methods are also available as generics in the `array` library._

#### Accessor methods

* `myArray:copy()` -- returns a new array containing copied items
* `myArray:find()` -- search the array
* `myArray:count()` -- count items in the array (optionally using custom filter)
* `myArray:has()` -- check for presence of specific item
* `myArray:pick()` -- returns a new array containing matching items
* `myArray:random()` -- return a random item from the array

#### Translator methods

* `myArray:chunk()` -- create a new array consisting of `{k,v}` chunks
* `myArray:explode()` -- convert the array in to an expression list
* `myArray:keys()` -- create a new array from the keys in the array
* `myArray:map()` -- create a new array by iterating a translator function
* `myArray:tostring()` -- convert the array in to a string
* `myArray:values()` -- create a new array from the values in the array

#### Mutator methods

The following methods change the contents of the array:
* `myArray:clear()` -- remove all items from the array
* `myArray:cut()` -- remove range of items from the array
* `myArray:overwrite()` -- paste new items over existing items
* `myArray:paste()` -- add new items to the array
* `myArray:splice()` -- remove items, then insert new items in their place
* `myArray:state()` -- alter instance state
* `myArray:trim()` -- remove matching items from both ends of the array
* `myArray:trimmer()` -- remove matching items from the array

The following methods reorder the array index:
* `myArray:drag()` -- relocate items within the array
* `myArray:reverse()` -- reverse the array order
* `myArray:shuffle()` -- randomly shuffle the array order
* `myArray:sort()` -- reorder the array

#### Iterator methods

* `myArray:all()` -- return true if all items match criteria
* `myArray:any()` -- return true if any item matches criteria
* `myArray:each()` -- apply a function to each item in the array
* `myArray:forwards()` -- traverse the array from first to last item
* `myArray:backwards()` -- traverse the array from last to first item
* `myArray:sortedBy()` -- traverse the array in custom order

#### Event methods

* `myArray:__tostring()` -- eg. `'array (table: 0x0002cf70)'`

### States

* `mode_default` -- normal functionality
* `mode_readonly` -- disable mutator methods
* `feature_concat` -- allow arrays to be concatenated with `..`

## Array library

### Coercer

* `array()` -- coerce an object to be array-like

### Methods

The `array` library provides generic forms of instance methods listed earlier; they can be used on any array-like object.

```lua
local str = 'foobar'
local cut = array.cut( str, 2, 4 )
print( str ) -- 'far'

for k,v in array.forwards( str ) do
  print( k, v ) -- '1 f', '2 a', '3 r'
end

local tbl = {}
array.paste( tbl, cut )
array.toString( tbl ) -- 'o,o,b'
```