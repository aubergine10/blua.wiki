### Proxy Interface

By default, the interface to your class contains everything required to completely wreck your class if used incorrectly. Should you need to prevent other scripts from doing silly things, but still allow them to create instances, you can make a proxy constructor as follows:

```lua
do
    local self = MyClass

    local PublicInterface = function( ... )
        return MyClass( ... )
    end
end
```

The `PublicInterface` (or whatever you want to call it) can then be returned by your library to the calling script as a sharable constructor for your class.

A potential downside of this approach is that any script trying to create a subclass of your class will not have access to a real interface so the Object class will be as a default superclass should they try.