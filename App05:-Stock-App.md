# App05: Product Stock Application (with console based UI)
## Description
This is the first BlueJ application that will offer a user interface so that the application can be run by a user without using the BlueJ Object Bench.  It is based on the Stock Manager which contained a list of products that were being stocked and sold.

This application uses the **StockManager** and **Product** classes from App04 and adds a user interface class **StockApp** and a **Program** class which can be used to run the application without having to create any objects first.

The **InputReader** class is there to assist simple user input in the terminal window sometimes referred to as the console or command window.

![Class Diagram](https://github.com/BNU-CO452/BlueJ-Apps/blob/master/images/appo5-classes.jpg)

## Requirements
### Feature 1 Program Heading
The program should print out a simple heading with the name of the application and the author name (you).  It should look something like what is shown below   

![Program Heading](https://github.com/BNU-CO452/BlueJ-Apps/blob/master/images/ProgramHeading.jpg)

### Feature 2 User Menu
The first feature that is required by the user is to be offered a menu of choices.  The user will enter their choice as a word, and in the first instance the menu can just offer the following choices:-
1. Add Product to Stock
2. Remove a product from stock
3. Print all the products in stock
4. Quit the application
### Features 3, 4, 5 & 6
1. When the user inputs "Add" the user can add a new product
2. When the user inputs "Remove" the user can remove a product
3. When the user inputs "Print" all the products in stock are printed
4. When the user inputs "Quit" the application ends

## Program Design

### UML: Use Case Diagram

![UML: Use Case Diagram](https://github.com/BNU-CO452/BlueJ-Apps/blob/master/images/UCD-App05.jpg)

### UML: Class Diagram (10 marks)

![UML: Class Diagram]()
*The student must insert a full UML diagram here!*
## Testing

### Black Box Testing (10 marks)
*The student complete the following black box tests*
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|
| 01 | Add Product | Code = 101, Name = "Product 1" | Product added |  | |
| 02 | Add Product | Code = 102, Name = "Product 2" | Product added |  | |
| 03 | Add Product | Code = 103, Name = "Product 3" | Product added |  | |
| 04 | Add Product | Code = 104, Name = "Product 4" | Product added |  | |
| 05 | Add Product | Code = 105, Name = "Product 5" | Product added |  | |
| 06 | Duplicate Product | Code = 103, Name = "Product 3" | Error Message |  | |
| 07 | Blank Product Name | Code = 106, Name = "" | Error Message |  | |
| 08 | Remove Product | Code = 103| Product removed |  | |
| 09 | Remove Product | Code = 203| Error Message |  | |
| 10 | Print  | Print Chosen | 4 products listed |  | |

## Evaluation (10  Marks)
*The student must write a simple evaluation*





