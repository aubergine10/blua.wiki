> Very much under construction, just dumping info here at moment.

# Array class

Stores and manipulates a series of values that are sequentially ordered by numeric indices (keys).

## Environment

## Globals


## Iterating items

The following iterators are ideally suited to arrays: [ipairs](), [bipairs](bipairs.md), [ripairs](ripairs.md) and [spairs](spairs.md).

### :forwards( from, to )

Iterate array elements forwards, from start to end.

### :backwards( from, to )

Iterate array elements backwards, from end to start.

### :sortedby( sorter, reverse, from, to )

## Adding items

### :overlay( items, at, from, to )

Adds a list of items to the array, overwriting existing items where applicable.

### :paste( items, at, from, to )

Inserts a list of items in to the array.

### :pastebefore( ... )

Inserts a list of values at the start of the array.

### :pastevals( at, ... )

Inserts a list of values within the array.

### :pasteafter( ... )

Inserts a list of values at the end of the array.

### :splice( at, items, removeLen )

Adds and removes items from the array.

## Copying items

### :copy( from, to )

Copies items from the array.

### :copyfirst( count )

Copies items from the start of the array.

### :copysome( from, count )

Copies items from the array.

### :copylast( count )

Copies items from the end of the array.

## Searching items

### :find( match, all, from, to, ... )

Returns a list of matching items from the array.

### :findfirst( match, ... )

Returns a list of matching items from the start of the array.

### :findlast( match, ... )

Returns a list of matching items from the end of the array.

### :has( key )

Returns true if the specified key exists in the array.

### :any( match, ... )

Returns true if any item in the array matches.

### :all( match, ... )

Returns true if all items in the array match.

### :random( from, to )

Returns a random item from the array.

## Reordering items

### :sort( sorter, ... )

Sorts the array, optionally via a custom sorter.

### :shuffle()

Randomises the order of the array.

### :reverse()

Reverses the order of the array.

### :drag( from, to, count )

Moves a chain of items within the array.

## Transposing items

### :split( from, to )

Splits the array in to a list of values.

### :join( ... )

Converts a list of values in to an array.

### :keys()

Returns an array of keys from the array.

### :values()

Returns an array of values from the array.

### :map( converter, ... )

Creates a new array based on values in the array.

### :filter( match, from, to, ... )

Creates a new array consisting of matched items from the array.

## Removing items

### :clear()

Removes all items from the array.

### :cut( from, to )

Removes items from the array.

### :cutfirst( count )

Removes items from the start of the array.

### :cutlast( count )

Removes items from the end of the array.

### :cutsome( from, count )

Removes items from the array.

### :splice( at, items, removeLen )

Adds and removes items from the array.

### :trim( match, ... )

Removes matching items from start and end of array.

### :trimfirst( match, ... )

Removes matching items from the start of the array.

### :trimlast( match, ... )

Removes matching items from the end of the array.

### :trimmer( match, from, to, all, ... )

Removes matching items from the array.
