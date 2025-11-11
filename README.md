🧩 Problem Statement

Design and implement a Student Management System using the concepts of inheritance, polymorphism, and interfaces.

The program should include:

An abstract class Person containing common attributes such as name and email.

A derived class Student extending Person, which adds fields like rollNo, course, marks, and grade.

An interface RecordActions defining methods for record operations like add, update, delete, and view.

A StudentManager class that implements this interface and handles all CRUD operations, while preventing duplicate roll numbers.

The system must demonstrate method overriding, method overloading, and the use of abstract methods.

⚙️ Class Hierarchy
Class/Interface	Type	Description
Person	Abstract Class	Contains common fields: name, email and abstract method displayInfo()
Student	Concrete Class (extends Person)	Adds fields rollNo, course, marks, grade; overrides displayInfo()
RecordActions	Interface	Declares methods: addStudent(), deleteStudent(), updateStudent(), searchStudent(), viewAllStudents()
StudentManager	Class (implements RecordActions)	Implements CRUD operations; demonstrates polymorphism and encapsulation
🧠 Key Concepts Demonstrated

Abstraction: Using abstract class Person.

Inheritance: Student class inherits from Person.

Polymorphism: Demonstrated through method overriding and interface implementation.

Encapsulation: Data members are managed using getter/setter methods.

Interfaces: RecordActions defines structure for operations.

Final, Static & Overloading Concepts: Shown through final methods and overloaded versions of displayInfo().

💻 Sample Output
Student Info: Roll No: 101 Name: Ankit Email: ankit@mail.com Course: B.Tech
Student Info: Roll No: 102 Name: Riya Email: riya@mail.com Course: M.Tech Research Area: AI

[Note] Overloaded display method:
Student Info: Roll No: 101 Name: Ankit Email: ankit@mail.com Course: B.Tech

This is a final method in a final class.
Finalize method called before object is garbage collected.

🗂 Folder & File Structure
Assignment2/
│
├── Person.java
├── Student.java
├── RecordActions.java
├── StudentManager.java
└── Main.java

🚀 How to Run

Save all .java files in a single folder (e.g., Assignment2).

Open the terminal/command prompt in that folder.

Compile all files using:

javac *.java


Run the main program:

java Main

📈 Expected Learning Outcomes

After completing this assignment, you will be able to:

Use inheritance and interfaces effectively in Java.

Implement polymorphism through method overriding and overloading.

Work with abstract classes and final methods.

Create structured, modular code using OOP principles.

🧾 Conclusion

This assignment successfully demonstrates advanced object-oriented features in Java, including inheritance, polymorphism, interfaces, and abstraction.
It provides a foundation for building larger, scalable object-oriented applications.
