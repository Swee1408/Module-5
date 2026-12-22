# # Constructors in Python: Welcome Message with Student Name

## 🎯 Aim
To write a Python program that creates a **Student** class with a **default constructor** and a method to display a welcome message along with the student’s name provided by the user.

## 🧠 Algorithm
1. **Get user input**: Accept the student's name from the user.
2. **Define the class**: Create a class `Student` with a default constructor (`__init__`).
3. **Default Constructor**: In the constructor, assign the user input (student name) to an instance variable `self.a`.
4. **Display Message**: Define a method `show` that prints "This is non-parameterized constructor" and a welcome message with the student’s name.
5. **Execute the Program**: Instantiate the `Student` class and call the `show` method.

## 🧾 Program

```
class Student:
    def __init__(self):
        self.a = name

    def show(self):
        print("This is non-parameterized constructor")
        print("Welcome", self.a)

name = input("Enter student name: ")

s = Student()
s.show()
```

## Output
<img width="330" height="100" alt="image" src="https://github.com/user-attachments/assets/6872ed48-3684-4fd2-88e5-04c2ad7e991e" />

## Result
# **Constructors in Python: Welcome Message with Student Name**

## **🎯 Aim**

To write a Python program that creates a `Student` class with a default constructor and displays a welcome message with the student's name.

## **🧠 Algorithm**

1. Get the student's name from the user.
2. Define a class named `Student`.
3. Create a default constructor using `__init__()`.
4. Store the student name in `self.a`.
5. Define a method named `show()`.
6. Display the constructor message and welcome message.
7. Create an object and call the `show()` method.

## **🧾 Program**

```
class Student:    def __init__(self):        self.a = name    def show(self):        print("This is non-parameterized constructor")        print("Welcome", self.a)name = input("Enter student name: ")s = Student()s.show()
```

## **📌 Output**

```
Enter student name: Swetha
This is non-parameterized constructor
Welcome Swetha
```

## **✅ Result**

Thus, the Python program to create a Student class using a default constructor and display a welcome message with the student's name was successfully executed.
