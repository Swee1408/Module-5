# Destructor in Python

This project demonstrates how to implement a **destructor** in Python using a simple class.

## 🚀 Overview

The program defines a class `Demo` with:

- A **constructor** `__init__` that initializes an instance variable and prints a message.
- A **destructor** `__del__` that prints a message when the object is destroyed.

## 🧠 Algorithm

1. Define a class named `Demo`.
2. Inside the class, define the `__init__` method:
   - Initialize an instance variable `status` with the value `"Alive"`.
   - Print the value of `status`.
3. Define the `__del__` method:
   - Print a message indicating the object is being destroyed.
4. Outside the class:
   - Create an instance of the `Demo` class.
   - Delete the object using the `del` keyword.
## Program
```
class Demo:
    def __init__(self):
        self.status = "Alive"
        print(self.status)

    def __del__(self):
        print("Object is being destroyed")

obj = Demo()

del obj
```

## 🧪 Output
<img width="232" height="73" alt="image" src="https://github.com/user-attachments/assets/e0ea8ded-b1af-4239-b230-601c3db38dab" />

## Result
# **Destructor in Python**

## **🎯 Aim**

To write a Python program to demonstrate a destructor using the `__del__()` method.

## **🧠 Algorithm**

1. Define a class named `Demo`.
2. Create a constructor `__init__()`.
3. Initialize the variable `status` with `"Alive"`.
4. Print the status value.
5. Define a destructor `__del__()`.
6. Print a message when the object is destroyed.
7. Create an object and delete it using `del`.

## **💻 Program**

```
class Demo:    def __init__(self):        self.status = "Alive"        print(self.status)    def __del__(self):        print("Object is being destroyed")obj = Demo()del obj
```

## **🧪 Output**

```
Alive
Object is being destroyed
```

## **✅ Result**

Thus, the Python program to demonstrate a destructor using the `__del__()` method was successfully executed and the expected output was obtained.
