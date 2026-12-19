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

```python
class Student:

    def __init__(self, name="Guest"):
    
        # Default constructor (uses a default value if no name is passed)
        
        self.a = name

    def show(self):
    
        print("This is non-parameterized constructor")
        
        print(f"Welcome, {self.a}!")


def main():

    student_name = input("Enter the student's name: ").strip()

    if student_name:
    
        student = Student(student_name)
        
    else:
        student = Student()

    student.show()


if __name__ == "__main__":

    main()
```
## Output
```text
Enter the student's name: Varshini

This is non-parameterized constructor

Welcome, Varshini!
```
## Result
Successfully wrote a Python program that creates a **Student** class with a **default constructor** and a method to display a welcome message along with the student’s name provided by the user.
