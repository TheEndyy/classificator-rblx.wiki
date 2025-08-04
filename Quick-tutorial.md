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
Here we overrode getting, setting and deleting behavior with \_\_getattr__, \_\_setattr__ and \_\_delattr__ methods. It's unrecommended to use those normally because of a better alternative (Properties)

To be continued for:
- Type checking
- Access modifiers
- Properties
- Asynchronous execution