## Before reading that make sure you have at least basic OOP knowledge!!!

This short tutorial will show you some Classificator basics

# Creating a class

Let's start with a simple class
```lua
local Class = require(Classificator)

local newClass = Class.new("newClass", nil, function(cls)

end)
```
At first we have to define a Class variable and require the Classificator module with require() function. Then we create a class named newClass with Class.new() function and store it in the newClass variable. Class.new() accepts class' name as the first argument, superior class(es) as the second argument and class body function as the third argument. Our class has some default properties such as \_\_clsname__ which is the class name, \_\_dict__ which is the dictionary that stores all **public** attributes and functions, \_\_issubclass__ which defines if the class is inherited from any other class than BaseClass and \_\_isclassinherited__ which defines if the class is directly inherited from BaseClass.

Currently our class doesn't have any feature, let's fix that.
```lua
local Class = require(Classificator)

local newClass = Class.new("newClass", nil, function(cls)
    cls.attr = 10
    cls.fn = function() 
        return 10 
    end
    cls.method = function(self)
        print(self.attr)
    end
end)

print(newClass.attr) --> 10
print(newClass.fn()) --> 10
print(newClass:method()) --> 10
```
Now our class has it's own features such as an attribute, a function and a method. We can set attributes (e.g. tbl.index = value) and get them (e.g. tbl.index) by indexing it as a table

# Inheritance

Let's say we want to have multiple classes with similar behavior, in that case we can use **Inheritance**.
To stop defining the same behavior for every class we'll need a superior class
```lua
local Class = require(Classificator)

local Animal = Class.new("Animal", nil, function(cls)
    cls.isMoving = false
    cls.Move = function(self)
        self.isMoving = true
        print("Moving")
    end
end)

local Dog = Class.new("Dog", Animal, function(cls)
    print(cls.isMoving) --> false
    cls:Move() --> Moving
    print(cls.isMoving) --> true
    print(Animal.isMoving) --> false
end)
```
In this example we define a class named Animal with the isMoving attribute and the Move method with parameter self. Self parameter is whatever table/class/object we provide. Then we define the Dog subclass which is inherited from Animal class and means we can access Animal class' attributes if the Dog class doesn't have an indexed attribute. When we call Animal's Move method and provide Dog class as self we only modify it and not Animal class because we index self parameter.

## Overriding

But what if we want custom behavior for a subclass? We can override the Move method.
```lua
local Animal = Class.new("Animal", nil, function(cls)
    cls.isMoving = false
    cls.Move = function(self)
        self.isMoving = true
        print("Moving")
    end
end)

local Dog = Class.new("Dog", Animal, function(cls)
    print(cls.isMoving) --> false
    cls:Move() --> Moving
    print(cls.isMoving) --> true
    print(Animal.isMoving) --> false
end)

local Bird = Class.new("Bird", Animal, function(cls)
    cls.Move = function(self)
        self.isMoving = true
        print("Flying")
    end
    cls:Move() --> Flying
end)
```
Here we defined the Bird subclass inherited from Animal class and overrode the Move method for it. Technically it does the same thing but outputs "Flying" instead of "Moving"

## Multi-inheritance

We can also inherit from several classes at once. It's called multi-inheritance
```lua
local Class = require(Classificator)

local Letter = Class.new("Letter", nil, function(cls)
    cls.isLetter = true
end)

local Symbol = Class.new("Symbol", nil, function(cls)
    cls.isSymbol = true
end)

local A = Class.new("A", {Letter, Symbol}, function(cls)
    print(cls.isSymbol) --> true
    print(cls.isLetter) --> true
end)
```
In this example we defined Letter, Symbol and A classes. A class inherits from both Letter and Symbol classes and has all their attributes.

# Creating objects
We were working with classes the whole time, but now it's time for objects (instances). An object is an instance of a certain class, where class acts as a scheme/blueprint for it. Class defines how objects are created, initialized, how their attributes are gotten, set and deleted. We can create an object by calling \_\_new__ method of a class or calling the class as a function, both ways return an object as well. Objects, same as classes, can have their own attributes and methods, but can still access its class attributes and methods if they don't have a specific attribute.
```lua
local Animal = Class.new("Animal", nil, function(cls)
    cls.isMoving = false
    cls.Move = function(self)
        self.isMoving = true
        print("Moving")
    end
end)

local Dog = Class.new("Dog", Animal, function(cls)
    print(cls.isMoving) --> false
    cls:Move() --> Moving
    print(cls.isMoving) --> true
    print(Animal.isMoving) --> false
end)

local Bird = Class.new("Bird", Animal, function(cls)
    cls.Move = function(self)
        self.isMoving = true
        print("Flying")
    end
    cls:Move() --> Flying
end)

local bird1 = Bird() --> Bird instance
local bird2 = Bird() --> Bird instance
local dog = Dog() --> Dog instance
```
We created some instances of several classes, but they are all identical. If we want to make instances different or implement their logic we can the initializer function. But at first, let's define an initializer (\_\_init__).
```lua
local Bird = Class.new("Bird", Animal, function(cls)
    cls.__init__ = function(self, name)
        self.name = name
        self.GetName = function(self)
            return `My name is {self.name}`
        end
    end
end)

local bird1 = Bird("Thomas")
local bird2 = Bird("Andrew")
print(bird1.name) --> Thomas
print(bird2.name) --> Andrew
print(bird1:GetName()) --> My name is Thomas
```
Now our created objects are unique and have their own attributes.

## Getters, setters and deleters

You might want to have custom behavior for your objects such as custom getters, setters and deleters
```lua
local Bird = Class.new("Bird", Animal, function(cls)
    cls.__init__ = function(self, name)
        self.name = name
        self.GetName = function(self)
            return `My name is {self.name}`
        end
    end
    cls.__getattr__ = function(self, index)
        return `Attribute {index}: {Class.BaseClass.__getattr__(self, index)}`
    end
    cls.__setattr__ = function(self, index, value)
        if type(value) == "number" then
            Class.BaseClass.__setattr__(self, index, value+100)
        else
            Class.BaseClass.__setattr__(self, index, value)
        end
    end
    cls.__delattr__ = function(self, index)
        local value = Class.BaseClass.__getattr__(self, index)
        if type(value) == "number" then
            Class.BaseClass.__setattr__(self, index, 0)
        else
            Class.BaseClass.__setattr__(self, index, nil)
        end
    end
end)

local bird = Bird("Thomas")
bird.number = 100
print(bird.number) --> Attribute number: 200
bird.number = nil
print(bird.number) --> Attribute number: 0
```
Here we changed getting, setting and deleting behavior with \_\_getattr__, \_\_setattr__ and \_\_delattr__ methods. It's unrecommended to use those normally because of a better alternative (Properties)

## Math operators

Sometimes you would want to be able to use math operators on your objects. You can do that by overriding class' math operator methods such as \_\_add__.
Let's create a simple Vector3 class.
```lua
local Vector3 = Class.new("Vector3", nil, function(cls: Class.Class) 
	cls.__str__ = function(self)
		return `Vector3 {self.X}, {self.Y}, {self.Z}, {self.Length}L`
	end
	
	cls.__init__ = function(self, X, Y, Z)
		local params = {X or 0,Y or 0,Z or 0}
		for i, k in params do
			if type(k) ~= "number" then
				params[i] = 0
			end
		end
		X = params[1]
		Y = params[2]
		Z = params[3]
		self.X = Class.property(X)
		self.Y = Class.property(Y)
		self.Z = Class.property(Z)
		self.Length = Class.property(math.sqrt(X^2+Y^2+Z^2))
		local len = self.Length
		self.Unit = if (len - 1 >= 0 and len - 1 <= 0.000000001) or len == 0 then self else Class.property(cls(X/len, Y/len, Z/len))
	end
	
	cls.zero = Class.property(cls())
	cls.one = Class.property(cls(1, 1, 1))
	
	cls.__add__ = function(self, value)
		if Class.isinstance(value, cls) then
			return cls(self.X+value.X, self.Y+value.Y, self.Z+value.Z)
		end
	end
	cls.__sub__ = function(self, value)
		if Class.isinstance(value, cls) then
			return cls(self.X-value.X, self.Y-value.Y, self.Z-value.Z)
		end
	end
	cls.__mul__ = function(self, value)
		if Class.isinstance(value, cls) then
			return cls(self.X*value.X, self.Y*value.Y, self.Z*value.Z)
		elseif type(value) == "number" then
			return cls(self.X*value, self.Y+value, self.Z+value)
		end
	end
	cls.__div__ = function(self, value)
		if Class.isinstance(value, cls) then
			return cls(self.X/value.X, self.Y/value.Y, self.Z/value.Z)
		elseif type(value) == "number" then
			return cls(self.X/value, self.Y/value, self.Z/value)
		end
	end
	cls.__idiv__ = function(self, value)
		if Class.isinstance(value, cls) then
			return cls(self.X//value.X, self.Y//value.Y, self.Z//value.Z)
		elseif type(value) == "number" then
			return cls(self.X//value, self.Y//value, self.Z//value)
		end
	end
	
	local newvector = cls(1, 2, 3)
	local othervector = newvector + cls(4, 5, 6)
	print(othervector) --> Vector3 5, 7, 9, 12.449899597988733L
end)
```
In this example we created 2 Vector3 instances and summed them to get a new Vector3.

# Type checking

Sometimes we need to make sure we are working with correct objects and classes. In order to do that we can use Classificator.isinstance and Classificator.issubclass functions, where isinstance is intended for objects and issubclass is intended for classes.

## isinstance
isinstance function is used to know if the provided is an instance of some provided class or classes.
```lua
local Animal = Class.new("Animal", nil, function(cls)

end)

local Dog = Class.new("Dog", Animal, function(cls)

end)

local Bird = Class.new("Bird", Animal, function(cls)

end)

local bird1 = Bird()
local bird2 = Bird()
local dog = Dog()
print(Class.isinstance(dog, Animal)) --> true
print(Class.isinstance(dog, Bird)) --> false
print(Class.isinstance(bird, Bird)) --> true
print(Class.isinstance(bird, Animal)) --> true
```
Here we know that both Dog and Bird are Animals, but Dog is not Bird and Bird is not Dog.

## issubclass
issubclass is used to know if a class is a subclass of some provided class or classes (inherited from it/them)
```lua
local Animal = Class.new("Animal", nil, function(cls)

end)

local Dog = Class.new("Dog", Animal, function(cls)

end)

local Bird = Class.new("Bird", Animal, function(cls)

end)

print(Class.issubclass(Dog, Animal)) --> true
print(Class.issubclass(Dog, Bird)) --> false
print(Class.issubclass(Bird, Bird)) --> true
print(Class.issubclass(Bird, Animal)) --> true
```
Results are same as isinstance function's, except we used it for classes and not instances.

# Encapsulation
Encapsulation is a way to hide internal attributes and methods from a user with security purpose. Classificator has a whole Scope system to make encapsulation simple and fast. What is a scope? Scope is an execution point's place such as a random function, Class scope (internally defined class functions and methods) and Subclass scope (Access for subclasses and superior classes)

## Access modifiers
There are 3 access modifiers: public, protected and private. Let's examine all of them:
- Public modifier is the most common one and it's basically the most opened modifier but the most unsecure at same time. Public modifiers are defined by indexing a class or an object with a string that starts with anything but \_ or if it ends with \_. Public attributes can be accessed from any execution point, including Class and Subclass scopes.
- Protected modifier is safer as it can only be accessed in Class and Subclass scopes. Protected attributes are defined by indexing a class or an object with a string that starts with \_ and doesn't end with \_.
- Private modifier is the safest and can only be accessed in Class scope (A class and it's primary instances). Private modifiers are defined by indexing a class or an object with a string that starts with \_\_ and doesn't end with \_.

But what is the Class scope and where is it? Class scope is basically any function defined within class body function (the third argument we provide to Class.new) or in-scope functions (class body is in scope too).

To be continued for:
- Access modifiers
- Properties
- Asynchronous execution