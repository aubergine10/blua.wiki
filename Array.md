> Very much under construction, just dumping info here at moment.

Stores and manipulates a series of values that are sequentially ordered by numeric indices (keys).

## Inheritance

* Table
* Object

## Array class

### Properties

* `Array.isClass` -- `true`

### Methods

* `Array()` -- create a new array instance
* `Array:new()` -- create a new array instance
* `Array:extend()` -- create a new subclass
* `Array:extends()` -- 
* `Array:implode()`

### Events

* `__call()`
* `__tostring()`


## Array instances


### Properties

* `myArray.class` -- class instance library (Array)
* `myArray.state` -- state library
* `myArray.super` -- superclass instance library (Table)
* `myArray.isArray` -- `true`
* `myArray.isInstance` -- `true`
* `myArray.isObject` -- `true`
* `myArray.isTable` -- `true`

### Methods

#### Accessor methods

* `myArray:copy()`
* `myArray:explode()`
* `myArray:keys()`
* `myArray:tostring()`
* `myArray:values()`
* `myArray:chunk()` -- create a new array consisting of `{k,v}` chunks
* `myArray:find()` -- search the array
* `myArray:count()` -- count items in the array (optionally using custom filter)
* `myArray:has()` -- check for presence of specific item
* `myArray:any()` -- check for presence of a matching item anywhere the array
* `myArray:all()` -- check 
* `myArray:random()`

#### Mutator methods

The following methods change the contents of the myArray:
* `myArray:clear()`
* `myArray:cut()`
* `myArray:overwrite()` -- paste new items over existing items
* `myArray:paste()` -- add new items to the array
* `myArray:splice()` -- remove items from the array and insert new items in their place
* `myArray:trim()` -- remove matching items from both ends of the array
* `myArray:trimmer()` -- remove matching items from the array

The following methods reorder the array index:
* `myArray:drag()` -- relocate items within the array
* `myArray:reverse()` -- reverse the array order
* `myArray:shuffle()` -- randomly shuffle the array order
* `myArray:sort()` -- reorder the array

#### Iterator methods

The following iterators can be used in `for` loops:
* `myArray:forwards()` -- traverse the array from 1 to #
* `myArray:backwards()` -- traverse the array from # to 1
* `myArray:sortedBy()` -- traverse the array in custom order

* `myArray:map()` -- 
* `myArray:pick()` -- 

#### Events

* `myArray:__tostring()`

### States

* `default`
* `readonly` -- removes all mutator methods

## Array generics

Via the `array` library, array instance methods can also be used as generics on any array-like object. For example:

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