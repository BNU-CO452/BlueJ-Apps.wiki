# App03: Student Grades
## Description
The purpose of this application is to calculate the final grade for a student who has completed four modules when enrolled on a particular course
## Features
* Create **Student** with a name, id, and credits for completed modules
* Create **Course** with a code, title and final mark
* Create **Module** with a code, title and mark
* Enrol **Student** on a **Course**
* Add four **Module**s to a **Course**
* Award a mark to a **Student** for a **Module**
* Calculate a final mark for a **Student** completing the **Course** (the mean mark of four Modules)
* Calculate a final grade for a **Student** completing the **Course**
## Design
A simple version of this application can be created without using an **ArrayList** and without using repetition or loops.  These are the focus of Chapter 4.

Careful thought is needed to establish which class should be responsible for which feature and how to communicate between the classes.

See [Single Responsibility Principle](https://reflectoring.io/single-responsibility-principle/)
