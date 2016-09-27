A subclass can be derived from a class using a reserved method named `extend`.  
Similarly to `class()`, this method also takes an optional argument `name` and an optional argument `params` implemented as a table with named keys.  
The new subclass inherits its superclass attributes and methods.

```lua
local Window = class ("Window", { width = 150, height = 100})
local Frame = Window:extend("Frame", { color = "black" })

local appFrame = Frame()
print(appFrame.width, appFrame.height, appFrame.color) -- outputs 150, 100, "black"
````

A subclass has an attribute named `super` which points to its superclass.

```lua
print(Frame.super) -- outputs "class 'Window' (table: 0x0002ceb8)"
````

A subclass can have its own copies of its superclass attributes and method. Therefore, it can redefine them without affecting the superclass itself. However, a subclass still has free access to his superclass attributes and methods via `super`.

```lua
-- A base class "Window"
local Window = class ("Window", {x = 10, y = 10, width = 150, height = 100})

function Window:init(x, y, width, height)
  Window.set(self, x, y, width, height)
end

function Window:set(x, y, w, h)
  self.x, self.y, self.width, self.height = x, y, w, h
end

-- a "Frame" subclass
local Frame = Window:extend({color = 'black'})
function Frame:init(x, y, width, height, color)
  -- Calling the superclass constructor
  Frame.super.init(self, x, y, width, height)
  -- Setting the extra class member
  self.color = color
end

-- Redefining the set() method
function Frame:set(x,y)
  self.x = x - self.width/2
  self.y = y - self.height/2
end

-- An appFrame from "Frame" class
local appFrame = Frame(100,100,800,600,'red')
print(appFrame.x, appFrame.y) -- outputs 100, 100

-- Calls the new set() method
appFrame:set(400,400)
print(appFrame.x, appFrame.y) -- outputs 0, 100

-- Calls the old set() method in the superclass "Window"
appFrame.super.set(appFrame,400,300)
print(appFrame.x, appFrame.y) -- outputs 400, 300
````

Also, bear in mind classes are metatables of their subclasses.

```lua
local aClass = class("aClass")
local aSubClass= aClass:extend()
print(getmetatable(aSubClass)) -- outputs "class 'aClass' (table: 0x0002cee8)"
````

##`:classOf()`

This built-in function returns _true_ when the class from which the method is called is a superclass of a given class.

```lua
local aClass = class("aClass")
local aSubClass= aClass:extend()
print(aClass:classOf(aSubClass)) -- outputs true
````

It also returns _true_ even if the given class is not a direct subclass, as long as they are related.

```lua
local classLevelOne = class("classLevelOne")
local classLevelTwo = classLevelOne:extend("classLevelTwo")
local classLevelThree = classLevelTwo:extend("classLevelThree")

print(classLevelOne:classOf(classLevelTwo)) -- outputs true
print(classLevelOne:classOf(classLevelThree)) -- also outputs true
````

##`:subclassOf()`

This built-in function returns _true_ when the class from which the method is called is a subclass of a given class.

```lua
local aClass = class("aClass")
local aSubClass= aClass:extend()
print(aSubClass:subclassOf(aClass)) -- outputs true
````

It also returns _true_ even if the given class is not a direct superclass, as long as they are related.

```lua
local classLevelOne = class("classLevelOne")
local classLevelTwo = classLevelOne:extend("classLevelTwo")
local classLevelThree = classLevelTwo:extend("classLevelThree")

print(classLevelThree:subclassOf(classLevelTwo)) -- outputs true
print(classLevelThree:subclassOf(classLevelOne)) -- also outputs true
````