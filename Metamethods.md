Classes support *metamethods* as well as [[methods]]. Those metamethods are inherited by subclasses.  
Let us use this example to build a minimalistic `Vector` class.

```lua
local V = class("Vector")

-- Vector class constructor
function V:init(x, y)
  self.x, self.y = x or 0, y or 0
end

-- Custom tostring function, to display vector instance components x and y
function V.__tostring(v)
  return ("Vector <%.2f, %.2f>"):format(v.x, v.y)
end

-- Adds two vectors, component-wise
function V.__add(v1, v2)
  local v = V()
  v.x = v1.x + v2.x
  v.y = v1.y + v2.y
  return v
end

-- Substracts two vectors, component-wise
function V.__sub(v1, v2)
  local v = V()
  v.x = v1.x - v2.x
  v.y = v1.y - v2.y
  return v
end

-- Multiplies two vectors, component-wise
function V.__mul(v1, v2)
  local v = V()
  v.x = v1.x * v2.x
  v.y = v1.y * v2.y
  return v
end

-- Divides two vectors, component-wise
function V.__div(v1, v2)
  local v = V()
  v.x = v1.x / v2.x
  v.y = v1.y / v2.y
  return v
end

-- Unary minus vector (similar to vector multiplied by -1)
function V.__unm(v)
  v.x = - v.x
  v.y = - v.y
  return v
end

-- Vector raised to power n, component-wise
function V.__pow(v, n)
  v.x = v.x ^ n
  v.y = v.y ^ n
  return v
end

-- Let us create two instance of our vector class
local v1 = V(2, 0.5)
local v2 = V(1, 0.7)

-- Let us perform operations on those vectors
print(v1 + v2) -- outputs Vector <3.00, 1.20>
print(v1 - v2) -- outputs Vector <1.00, -0.20>
print(v1 * v2) -- outputs Vector <2.00, 0.35>
print(v1 / v2) -- outputs Vector <2.00, 0.71>
print(- v1) -- outputs Vector <-2.00, -0.50>
print(v1 ^ 2) -- outputs Vector <4.00, 0.25>
````