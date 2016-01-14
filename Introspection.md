*30log* offers a set of library functions meant for introspection and inspecting special relationship between classes and instances. Let us go through all of them.

### `class.isClass(class, superclass)`

When given a single argument, `class.isClass()` returns _true_ if this argument is a class.

```lua
local aClass = class()
local aTable = {}
print(class.isClass(aClass)) -- outputs true
print(class.isClass(aTable)) -- outputs false
````

If a second argument `superclass` is provided, it returns _true_ if and only if `class` is an immediate subclass of `superclass`.

```lua
local superclass = class()
local subclass = superclass:extend()
print(class.isClass(subclass, superclass)) -- outputs true
local subclass2 = subclass:extend()
print(class.isClass(subclass2, superclass)) -- outputs false
````

### `class.isInstance(instance, class)`

When given a single argument, `class.isInstance()` returns _true_ if this argument is an instance of a class.

```lua
local aClass = class()
local instance = aClass()
local sometable = {}
print(class.isInstance(instance)) -- outputs true
print(class.isInstance(sometable)) -- outputs false
````

If a second argument `class` is supplied, it returns _true_ if and only if `instance` is an instance of `class`.

```lua
local aClass = class()
local instance = aClass()
print(class.isInstance(instance, aClass)) -- outputs true 
````

###`class:extends(superclass)`

`class:extends()` returns _true_ if a class derives from a given `superclass`, whether or not `superclass` is an immediate ancestor of `class`.

```lua
local superclass = class()
local subclass = superclass:extend():extend():extend()
print(subclass:extends(superclass)) -- outputs true
````