# Arithmetic Operations Using Multiple Inheritance in Python

This Python program demonstrates **multiple inheritance** by performing basic arithmetic operations — Addition, Subtraction, and Division — using three classes.

## 🎯 Aim

To write a Python program to calculate **Add, Sub & Division** using **Multiple Inheritance**.

## 🧠 Algorithm

1. **Define `Calculation1` class**
   - Contains `Summation(a, b)` method to return the sum of two numbers.
2. **Define `Calculation2` class**
   - Contains `Subtraction(a, b)` method to return the difference of two numbers.
3. **Define `Derived` class**
   - Inherits from both `Calculation1` and `Calculation2`.
   - Contains `Division(a, b)` method to return the division result.
4. **Input**
   - Prompt the user to enter two numbers.
5. **Process**
   - Create an object of the `Derived` class.
   - Call `Summation`, `Subtraction`, and `Division` methods.
6. **Output**
   - Display the results of the three operations.

## 💻 Program 
```
class Calculation1:
    def Summation(self, a, b):
        return a + b


class Calculation2:
    def Subtraction(self, a, b):
        return a - b


class Derived(Calculation1, Calculation2):
    def Division(self, a, b):
        return a / b


a = float(input("Enter first number: "))
b = float(input("Enter second number: "))

obj = Derived()

print("Addition:", obj.Summation(a, b))
print("Subtraction:", obj.Subtraction(a, b))

if b != 0:
    print("Division:", obj.Division(a, b))
else:
    print("Division by zero is not possible")
    ```
## Output Example
<img width="212" height="170" alt="image" src="https://github.com/user-attachments/assets/e7afd158-0788-4d4e-bc2c-3753415241aa" />
## Result
# **Arithmetic Operations Using Multiple Inheritance in Python**

## **🎯 Aim**

To write a Python program to perform addition, subtraction, and division using multiple inheritance.

## **🧠 Algorithm**

1. Define a class `Calculation1` for addition.
2. Define a class `Calculation2` for subtraction.
3. Create a class `Derived` that inherits both classes.
4. Define a method `Division` for division.
5. Get two numbers from the user.
6. Create an object of the `Derived` class.
7. Display the results of all three operations.

## **💻 Program**

```
class Calculation1:    def Summation(self, a, b):        return a + bclass Calculation2:    def Subtraction(self, a, b):        return a - bclass Derived(Calculation1, Calculation2):    def Division(self, a, b):        return a / ba = float(input("Enter first number: "))b = float(input("Enter second number: "))obj = Derived()print("Addition:", obj.Summation(a, b))print("Subtraction:", obj.Subtraction(a, b))if b != 0:    print("Division:", obj.Division(a, b))else:    print("Division by zero is not possible")
```

## **📌 Output Example**

```
Enter first number: 20
Enter second number: 10

Addition: 30.0
Subtraction: 10.0
Division: 2.0
```

## **✅ Result**

Thus, the Python program to perform addition, subtraction, and division using multiple inheritance was successfully executed and the expected output was obtained.

