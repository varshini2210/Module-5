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
```python
class Details:

    def __init__(self, name="", age=0):
    
        self.name = name
        
        self.age = age

    def getName(self):
    
        return self.name

    def getAge(self):
    
        return self.age


class Employee(Details):

    def __init__(self, name="", age=0, employee_id="", department=""):
    
        super().__init__(name, age)
        
        self.employee_id = employee_id
        
        self.department = department

    def getEmployeeDetails(self):
    
        print("\n--- Employee Details ---")
        
        print(f"Name       : {self.getName()}")
        
        print(f"Age        : {self.getAge()}")
        
        print(f"Employee ID: {self.employee_id}")
        
        print(f"Department : {self.department}")


class Patient(Details):

    def __init__(self, name="", age=0, patient_id="", disease=""):
    
        super().__init__(name, age)
        
        self.patient_id = patient_id
        
        self.disease = disease

    def getPatientDetails(self):
    
        print("\n--- Patient Details ---")
        
        print(f"Name      : {self.getName()}")
        
        print(f"Age       : {self.getAge()}")
        
        print(f"Patient ID: {self.patient_id}")
        
        print(f"Disease   : {self.disease}")


def main():

    print("Enter Employee Information:")
    
    emp_name = input("Name: ").strip()
    
    emp_age = int(input("Age: ").strip())
    
    emp_id = input("Employee ID: ").strip()
    
    department = input("Department: ").strip()

    employee = Employee(emp_name, emp_age, emp_id, department)

    print("\nEnter Patient Information:")
    
    pat_name = input("Name: ").strip()
    
    pat_age = int(input("Age: ").strip())
    
    pat_id = input("Patient ID: ").strip()
    
    disease = input("Disease: ").strip()

    patient = Patient(pat_name, pat_age, pat_id, disease)

    employee.getEmployeeDetails()
    
    patient.getPatientDetails()


if __name__ == "__main__":

    main()
```
## Sample Output
```text
Enter Employee Information:

Name: Karthik

Age: 32

Employee ID: E104

Department: Cardiology

Enter Patient Information:

Name: Meera

Age: 45

Patient ID: P209

Disease: Hypertension

--- Employee Details ---

Name       : Karthik

Age        : 32

Employee ID: E104

Department : Cardiology

--- Patient Details ---

Name      : Meera

Age       : 45

Patient ID: P209

Disease   : Hypertension
```
##Result

Successfully wrote a Python progam in which  the project demonstrates **Hierarchical Inheritance** using a base class `Details` and two derived classes `Employee` and `Patient`. The program collects and displays details for both employees and patients.


