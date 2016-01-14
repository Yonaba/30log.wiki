*30log* can be used to emulate the [singleton pattern](http://en.wikipedia.org/wiki/Singleton_pattern). A reference implementation is shipped with the library. Find it in the file [singleton.lua](https://github.com/Yonaba/30log/blob/master/30log-singleton.lua).  
This singleton class implementation is named "Singleton", by default.

```lua
local singletonClass = require '30log-singleton'
print(singletonClass.name) -- output "Singleton"
````

It cannot instantiate. Creating classes from this class raises an error.

```lua
local instance = singletonClass() -- raises an error!
````

Also, it cannot create subclasses. Creating a subclass from this class raises an error.

```lua
local subclass = singletonClass:extend() -- raises an error!
````

It implements a method named `getInstance`, which returns a private instance from this class.

```lua
local singleton = singletonClass:getInstance()
print(singleton.class) -- outputs "class 'Singleton' (table: 0x002bc520)"
````