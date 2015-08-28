This is a pseudo-statement similar to the `switch..case` statements found in many other languages.

```lua
choose "foo" {
    [   "foo" ] = next ,
    [   "bar" ] = print , -- foo  bar
    [ "xyzzy" ] = function(c,o) print(o..": Nothing happens.") ,
    [    true ] = false ,
    [ Default ] = "I have no idea what I am doing!" ,
    [     Nil ] = error
}
```

It's primary purpose is to improve code readability and simplicity, rather than performance, and as such should be used sparingly...

```lua
local myOptions = { --[[contents of the table above]] }
choose.optimise( myOptions );

-- sometime later...
function whatever()
    choose( "foo", "dog pilot" ):from( myOptions );
    -- foo  foo  I have no idea what I am doing!
end
```

...although there are some optimisations available :)

# Installation

( under construction )

## Environment

To use `choose()` you'll need Lua 5.1 or above, and the environment that blua is loaded into must expose the following native Lua features: `assert`, `ipairs`, `next`, `setmetatable` and `type`.

## Globals

This feature is much easier to use if you expose the globals `choose`, `Default` and `Nil`:

```lua
blua.toglobal(_G, "choose", "Default", "Nil");
```

If you don't you'll need to prefix those items with `blua.`, for example `blua.choose()`. See [Globals](Globals.md) for more details.

# Basic use

```lua
choose( choice ) {
    [ option1 ] = function() return "foo" end ,
    [ option2 ] = "bar" ,
    -- etc...
}
```

If the `choice` value matches an `option` value, the corresponding function will be called.

As you can see, the structure that contains the options and their values is just a normal table – so all normal table conventions apply within that structure.

## Function options

Functions will be passed a single parameter – the value of `choice` that caused the function to be invoked.

```lua
choose( choice ) {
    [ option1 ] = function( choice ) ... end ,
    -- etc...
```

*Note: As we'll see in later sections, there are actually some additional parameters depending on how you use the statement*.

Functions can provide return values, which can be collected by the calling script as follows:

```lua
local a, b = choose( choice ) {
    [ option1 ] = function( choice ) return 1, 2 end ,
    -- etc...
```

In the example above, `a` = `1` and `b` = `2` (assuming `choice==option1`). If no options match `choice` then a single `nil` will be returned.

## Primitive options

If the value associated with an option is *not* a function, the option value will be returned as a result should the option be matched to a choice.

```lua
local result = choose( choice ) {
    [ option1 ] = "this will be result if choice == option1" ,
    -- etc...
```

You can assign tables, numbers, strings, boolean or anything else to an option.

*Note: Primitives with a `__call()` metamethod will **not** be treated as function options. To alter this behaviour, see "Callable or not?" section later in this guide.*

## Fall-through options

If an option is chosen that has a value `next` then the value of the subsequent option will be chosen instead.

```lua
choose( "human" ) {
    [ "human" ] = next ,
    [ "ebola" ] = next ,
    [ "virus" ] = function( ... ) return ... end ,
    -- etc...
}
```

The option `"human"` will be matched, causing the next option (`"ebola"`) to be matched, which in turn causes the next option (`"virus"`) to be matched.

If the matched option is a function, it will receive a second parameter (actually, the second parameter is always there; we just didn't mention it until now for sake of brevity):

```lua
function( choice, option ) --[[ do stuff ]] end
```

The first parameter, `choice`, is the choice specified in the `choose()` statement. In the example above, it will have a value of `"human"`.

The second parameter, `option`, is the option that was eventually matched to invoke the function. In the example above, it will have a value of `"virus"`.

## Default option

You can provide a default option that will be used if none of the other options match your choice.

```lua
choose( "spiderman" ) {
    [ "aquaman" ] = "How can Aquaman control whales? Whales are mammals." ,
    [  Default  ] = "Some other superhero"
}
```

In the example above, there are no options matching to the choice of `"spiderman"`, so the `Default` option will be used instead.

*Note: The `Default` option **must** be specified in square brackets to prevent it being treated as a string literal*.

If the value associated with `Default` is a function, the first parameter will be the original choice (eg. `"spiderman"`) and the second parameter will be the pseudo-keyword `Default`.

See also: [Default keyword](Default.md)

## Nil option

If a `choice` is not specified in the `choose()` statement, or the value of `choice` equates to `nil`, the statement will automatically match to the `Default` option (if present).

If you would like to handle the `nil` scenario separately, you can specify a `Nil` (*with an uppercase "N"*) option:

```lua
local superhero; -- oops, forgot to assign a value!

choose( superhero ) {
    [ "aquaman" ] = "How can Aquaman control whales? Whales are mammals." ,
    [  Default  ] = "Some other superhero" ,
    [    Nil    ] = "These are not the droids you are looking for"
}
```

In the example above, `superhero` doesn't have a value so the statement would normally try and match it to the `Default` option. However, because we've specified a `Nil` option, that will be matched instead.

*Note: The `Nil` option **must** be specified in square brackets to prevent it being treated as a string literal*.

If the value associated with `Nil` is a function, the second parameter will be `Nil`. The first parameter will usually be `nil`, except when the `Nil` option was reached due to prior fall-through options in which case it will be the value of the choice that caused that to happen.

See also: [Nil keyword](Nil.md)

# Advanced Use

There are some additional ways to use the `choose` statement...

## Cached options

In all examples above, we've defined a table and functions as part of the `choose()` statement. While this approach is convenient, it is not efficient; every time the statement is used additional RAM allocation and closures will be generated, impairing performance of your script.

To avoid this issue you can define the options table (and, if applicable, its functions) separately and then pass it in to the choose statement using the `:from()` method like this:

```lua
local myOptions = {
    [ "aquaman" ] = "How can Aquaman control whales? Whales are mammals." ,
    [  Default  ] = "Some other superhero" ,
    [    Nil    ] = "These are not the droids you are looking for"
}

-- some time later...
function whatever(choice)
  return choose(choice):from(myOptions);
end
```

## Callable or not?

By default, when the `choose()` statement matches a function option it will call the function and use its return value as the choice result. You can change this behaviour by passing in a settings table.

```lua
choose(choice):from(myOptions, mySettings);
```

If you don't specify any settings, the default settings will be used:

```lua
{ functions = true, metacall = false }
```

The properties of the settings table are:

* functions – option values of type `"function"` ("function options")
* metacall – option values with a `__call()` metamethod

The boolean property value determines what will happen to the associated option type:

* `true` – call the `function` or `__call()` metamethod (as applicable) and use its return value as the option result
* `false` – treat the option value as a primitive and use it as the option result

For example, if you wanted `choose()` to return functions rather than calling them, you could do this:

```lua
local mySettings = { functions = false, metacall = false }

local myFunctions = {
    foo = function() print("foo") end ,
    bar = function() print("bar") end ,
    -- etc...
}

local fn = choose("foo"):from(myFunctions, mySettings);

fn() -- "foo"
```

In this case, any function options will return the functions rather than their return values. This can be really handy when you want to choose a function from a list.

## Function parameters

A side-effect of defining the options table separately is that functions won't have access to the scope from which the `choose()` statement is called.

To overcome this you can use pass one or more additional parameters to functions:

```lua
local myOptions = {
    -- snip --
    [ "virus" ] = function(o,c,name) return name end ,
    -- snip --
}

-- some time later...
function whatever()
    local result = choose("virus"):from(myOptions, nil, "human");
end
```

In the example above, `result` would have the value `"human"`.

*Note: The `nil` in the example is just to skip over the callable settings parameter (it will use default settings if `nil` or you can specify custom settings if desired*).

So, we started off saying the function options could only have one parameter, then we added a second, and now we just showed that you can add potentially thousands of your own parameters. Well, that escalated quickly!

## Optimising options

When using `next` fall-through options, the `choose()` statement has to iterate multiple items to locate a return value. You can remove this latency by optimising the options table as follows:

```lua
local myOptions = {
    [ "human" ] = next ,
    [ "ebola" ] = next ,
    [ "virus" ] = function(c,o) return o end ,
    -- etc...
}

choose.optimise(myOptions);
```

After calling `choose.optimise()` any fall-through options will have their `next` replaced with the function or primitive option that they would ultimately result in.

For example, in the example above, the result would look like this:

```lua
{
    [ "human" ] = function(c,o) return o end ,
    [ "ebola" ] = function(c,o) return o end ,
    [ "virus" ] = function(c,o) return o end ,
    -- etc...
}
```

There is a side effect of optimising your options table – the second parameter of function options will be the option that was first matched.

Pre-optimisation, return values for various choices would look like:

* "human" -> "virus"
* "ebola" -> "virus"
* "virus" -> "virus"

Post-optimisation, the return values for various choices would look like:

* "human" -> "human"
* "ebola" -> "ebola"
* "virus" -> "virus"

If this is undesirable, you can skip function option optimisation (but still optimise everything else) by providing a second parameter in `choose.optimise()` as follows:

```lua
local mySettings = {functions = true, metacall = false};

choose.optimise(myOptions, mySettings);
```

The `mySettings` value should be a table in the same format as that described in the "Callable or not?" section earlier. Setting `functions` to `true` will **prevent** optimisation of function options.

If no settings are provided, everything – including function options – will be optimised.

## Multiple choices

You can perform multiple choices simply by passing additional parameters to the `choose()` statement, for example:

```lua
choose( choice1, choice2, ... ) { ... }

-- or, preferred...

choose( choice1, choice2, ...):from(myOptions)
```

Because there are now multiple results, and function options might provide multiple return values, the results are packed in to a nested array. If an option returns a nil value it can cause gaps in the array, so iterate the results using `pairs` instead of `ipairs`. 

```lua
local results = choose( choice1, choice2, ... ):from(myOptions);

-- iterate choice results
for choiceNum, returns in pairs(results) do
    -- 'returns' is a numerically indexed array of return values for choice 'choiceNum'
end
```

The common use of multi-choice is to trigger multiple functions based on the multiple choices, rather than to inspect return values.

## Cached choices

Normally the options are static and the choices vary. However, if you have the opposite scenario it's possible to pass cached choices to the `choose` statement as follows:

```lua
local myChoices = {
    [1] = "first" ,
    [2] = "second" ,
    -- etc...
}

-- some time later...
function doStuff( someOptions, ... )
    choose.from( myChoices, someOptions, mySettings, ... );
end

-- example call:
doStuff{
   first = "do this first" ,
   second = "do this second" ,
   -- etc...
}
```