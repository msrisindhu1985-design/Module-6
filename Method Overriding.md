# 🐟 Method Overriding-Fish and Shark Class Inheritance in Python

## 🧠 AIM:
To write a Python program that demonstrates class inheritance by creating a parent class `Fish` with a method `type`, and a child class `Shark` that overrides the `type` method.

## 📋 ALGORITHM:

1. Define the `Fish` class with a method named `type()` that prints `"fish"`.
2. Define the `Shark` class as a subclass of `Fish`, and override the `type()` method to print `"shark"`.
3. Create an instance of the `Fish` class named `obj_goldfish`.
4. Create an instance of the `Shark` class named `obj_hammerhead`.
5. Use a `for` loop to iterate over both objects.
6. Within the loop, call the `type()` method using the loop variable.
7. Output will demonstrate method overriding: printing `"fish"` and `"shark"` accordingly.

## 💻 PROGRAM:
```
# Parent class
class Fish:
    def type(self):
        print("fish")

# Child class overriding the type method
class Shark(Fish):
    def type(self):
        print("shark")

# Create instances of Fish and Shark
obj_goldfish = Fish()
obj_hammerhead = Shark()

# Iterate over both objects and call type()
for creature in (obj_goldfish, obj_hammerhead):
    creature.type()
```


## OUTPUT
fish
shark


## RESULT
Thus, the Python program to demonstrate method overriding using Fish as the parent class and Shark as the child class has been executed successfully, and the output was verified.
