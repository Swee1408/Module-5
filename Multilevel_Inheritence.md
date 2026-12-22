# Multilevel Inheritance Example in Python

This Python project demonstrates the concept of **Multilevel Inheritance** to collect and display the **name**, **age**, and **location** of a person.

## 🎯 Aim

To write a Python program that uses multilevel inheritance to get and display a person’s name, age, and location.

## 🧠 Algorithm

1. **Parent Class**  
   - `__init__(name)` initializes the `name` attribute.  
   - `getName()` returns the `name`.

2. **Child Class (inherits Parent)**  
   - `__init__(name, age)` initializes `name` using `super()` and adds `age`.  
   - `getAge()` returns the `age`.

3. **Grandchild Class (inherits Child)**  
   - `__init__(name, age, location)` initializes `name` and `age` using `super()` and adds `location`.  
   - `getLocation()` returns the `location`.

4. **Input & Output**  
   - Take user input for name, age, and location.  
   - Create an instance of `Grandchild`.  
   - Print all details using class methods.

## Program
```
class Parent:
    def __init__(self, name):
        self.name = name

    def getName(self):
        return self.name


class Child(Parent):
    def __init__(self, name, age):
        super().__init__(name)
        self.age = age

    def getAge(self):
        return self.age


class Grandchild(Child):
    def __init__(self, name, age, location):
        super().__init__(name, age)
        self.location = location

    def getLocation(self):
        return self.location


name = input("Enter Name: ")
age = input("Enter Age: ")
location = input("Enter Location: ")

obj = Grandchild(name, age, location)

print("Name:", obj.getName())
print("Age:", obj.getAge())
print("Location:", obj.getLocation())
```

## Sample Output
<img width="237" height="195" alt="image" src="https://github.com/user-attachments/assets/8046cab9-28f0-449e-b859-e5ccb5fbb39c" />
## Result
# **Multilevel Inheritance Example in Python**

## **🎯 Aim**

To write a Python program that uses multilevel inheritance to get and display a person's name, age, and location.

## **🧠 Algorithm**

1. Create a parent class with name attribute.
2. Create a child class that inherits the parent class and adds age.
3. Create a grandchild class that inherits the child class and adds location.
4. Use `super()` to initialize parent class attributes.
5. Get name, age, and location from the user.
6. Create an object of the grandchild class.
7. Display all details.

## **💻 Program**

```
class Parent:    def __init__(self, name):        self.name = name    def getName(self):        return self.nameclass Child(Parent):    def __init__(self, name, age):        super().__init__(name)        self.age = age    def getAge(self):        return self.ageclass Grandchild(Child):    def __init__(self, name, age, location):        super().__init__(name, age)        self.location = location    def getLocation(self):        return self.locationname = input("Enter Name: ")age = input("Enter Age: ")location = input("Enter Location: ")obj = Grandchild(name, age, location)print("Name:", obj.getName())print("Age:", obj.getAge())print("Location:", obj.getLocation())
```

## **🧪 Sample Output**

```
Enter Name: Swetha
Enter Age: 18
Enter Location: Chidambaram

Name: Swetha
Age: 18
Location: Chidambaram
```

## **✅ Result**

Thus, the Python program to demonstrate multilevel inheritance using Parent, Child, and Grandchild classes was successfully executed and the expected output was obtained.

