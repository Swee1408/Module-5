# Hierarchical Inheritance in Python

This Python project demonstrates **Hierarchical Inheritance** using a base class `Details` and two derived classes `Employee` and `Patient`. The program collects and displays details for both employees and patients.

## 🎯 Aim

To write a Python program that uses **Hierarchical Inheritance** to input and display **Employee** and **Patient** details.

## 📘 Description

- **Base Class:** `Details`
  - Stores common attributes: `name`, `age`
  - Provides methods: `getName()`, `getAge()`

- **Derived Class 1:** `Employee`
  - Inherits from `Details`
  - Adds: `employee_id`, `department`
  - Method: `getEmployeeDetails()`

- **Derived Class 2:** `Patient`
  - Inherits from `Details`
  - Adds: `patient_id`, `disease`
  - Method: `getPatientDetails()`

## 🧠 Algorithm

1. Create base class `Details` with common attributes.
2. Create `Employee` class extending `Details`, adding employee-specific data.
3. Create `Patient` class extending `Details`, adding patient-specific data.
4. Get user input for employee and patient data.
5. Display collected information using class methods.

## Program
```
class Details:
    def getName(self):
        self.name = input("Enter Name: ")

    def getAge(self):
        self.age = input("Enter Age: ")


class Employee(Details):
    def getEmployeeDetails(self):
        self.getName()
        self.getAge()
        self.employee_id = input("Enter Employee ID: ")
        self.department = input("Enter Department: ")

    def display(self):
        print("\nEmployee Details")
        print("Name:", self.name)
        print("Age:", self.age)
        print("Employee ID:", self.employee_id)
        print("Department:", self.department)


class Patient(Details):
    def getPatientDetails(self):
        self.getName()
        self.getAge()
        self.patient_id = input("Enter Patient ID: ")
        self.disease = input("Enter Disease: ")

    def display(self):
        print("\nPatient Details")
        print("Name:", self.name)
        print("Age:", self.age)
        print("Patient ID:", self.patient_id)
        print("Disease:", self.disease)


e = Employee()
e.getEmployeeDetails()
e.display()

p = Patient()
p.getPatientDetails()
p.display()
```
## Sample Output
<img width="241" height="543" alt="image" src="https://github.com/user-attachments/assets/ffbbaa39-9780-4c80-b512-dd247d206752" />
## Result
# **Hierarchical Inheritance in Python**

## **🎯 Aim**

To write a Python program that uses hierarchical inheritance to input and display Employee and Patient details.

## **🧠 Algorithm**

1. Create a base class named `Details`.
2. Define common attributes such as name and age.
3. Create a derived class `Employee`.
4. Create another derived class `Patient`.
5. Get employee and patient details from the user.
6. Display the details using class methods.

## **💻 Program**

```
class Details:    def getName(self):        self.name = input("Enter Name: ")    def getAge(self):        self.age = input("Enter Age: ")class Employee(Details):    def getEmployeeDetails(self):        self.getName()        self.getAge()        self.employee_id = input("Enter Employee ID: ")        self.department = input("Enter Department: ")    def display(self):        print("\nEmployee Details")        print("Name:", self.name)        print("Age:", self.age)        print("Employee ID:", self.employee_id)        print("Department:", self.department)class Patient(Details):    def getPatientDetails(self):        self.getName()        self.getAge()        self.patient_id = input("Enter Patient ID: ")        self.disease = input("Enter Disease: ")    def display(self):        print("\nPatient Details")        print("Name:", self.name)        print("Age:", self.age)        print("Patient ID:", self.patient_id)        print("Disease:", self.disease)e = Employee()e.getEmployeeDetails()e.display()p = Patient()p.getPatientDetails()p.display()
```

## **🧪 Sample Output**

```
Enter Name: Arun
Enter Age: 25
Enter Employee ID: E101
Enter Department: IT

Employee Details
Name: Arun
Age: 25
Employee ID: E101
Department: IT

Enter Name: Kumar
Enter Age: 40
Enter Patient ID: P101
Enter Disease: Fever

Patient Details
Name: Kumar
Age: 40
Patient ID: P101
Disease: Fever
```

## **✅ Result**

Thus, the Python program to demonstrate hierarchical inheritance using the base class `Details` and derived classes `Employee` and `Patient` was successfully executed.

