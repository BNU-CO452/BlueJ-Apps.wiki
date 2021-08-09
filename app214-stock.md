# App214: Stock Application (with console based UI)
*Students need to take a copy of this wiki page for their documentation, See [Wiki Documentation](https://github.com/BNU-CO452/BlueJ-Apps/wiki/CO452-Wiki-Documentation) which has a link to a video demonstration*
## Java IDEs
This is the first app that has a user interface, and therefore does not need to use the BlueJ Object-Bench which is a unique feature of BlueJ.
Some students might like to switch to a professional Java IDE at this point.  The recommended IDE is IntelliJ, please read the [Java IDE wiki page](https://github.com/BNU-CO452/BlueJ-Apps/wiki/Java-IDEs)
## Description
This is the first BlueJ application that will offer a user interface so that the application can be run by a user without using the BlueJ Object Bench.  It is based on the ProductList which contained a list of products that were being delivered and sold.

This application uses the **ProductList** and **Product** classes from App04 and adds a user interface class **StockApp** and a **Program** class which can be used to run the application without having to create any objects first.  The StockDemo is also used to provide test data in the form of a list of 10 products.

The **InputReader** class is there to assist simple user input in the terminal window sometimes referred to as the console or command window.

![Class Diagram](https://github.com/BNU-CO452-Derek/BlueJ-Apps21/blob/main/app215-stock/classes.jpg)

## Requirements
### Feature Stage 1 - User Output   
The application should be a standard Java Application with a **Program** class and a main() method which can be used without creating a Program object.
The main() method in the Program class should create a **StockApp** which can print out a simple heading with the name of the application and the author name (you) and a menu of choices for the user.  It should look something like what is shown below   
~~~java
public class Program
{
    private static StockApp app;
    
    public static void main(String[] args)
    {
        app = new StockApp();
        app.run();
    }
}
~~~
![Program Heading](https://github.com/BNU-CO452-Derek/BlueJ-Apps21/blob/main/app215-stock/menu.jpg) 
  
Most methods accesses by the user should include good, clear messages to the user (System.out.println), and any method should print out messages to the user that cover most of the simple mistakes a user could make.  Marks will be deducted for unclear or incomplete messages to the user.
### Features Stage 2 - User Menu
The first feature that is required by the user is to be offered a menu of choices.  The user will enter their choice as a word, and in the first instance the menu can just offer the following choices:-
1. **Add** Product to Product List
2. **Remove** Product by ID
2. **Print** all the products 
3. **Quit** the application
### Features Stage 3 - Additional Features
Once the basic menu is working then extend the menu to offer the following additional features.  You may want to use the **StockDemo** class to add more products to the stock to make testing easier.
1. **Remove** a product from stock list
2. **Deliver** a quantity of product (between 1 and 100)
3. **Sell** a quantity of product (between 1 and 100)
4. **Print** all the products in stock
5. **Search** and print a list of products based on part of the product name
6. **Low Stock** print a list of products whose stock levels are low (between 1 and 5)
7. **Re-Stock** Re-stock all the low stock items up to a set minimum level (between 1 and 10)
8. **Quit** the application     

## Program Design
### UML: Use Case Diagram
![UML: Use Case Diagram](https://github.com/BNU-CO452/BlueJ-Apps/blob/master/images/UCD-App05.jpg)

### UML: Class Diagram (10 marks)
#### Visual Paradigm
Visual Paradigm is a full CASE (Computer Aided Software Engineering) tool that can generate code from diagrams and diagrams from code.  Only the Standard Edition and above can create a class diagram from java code.  So you can use that by downloading and installing the 1 month free trial edition or use the Enterprise Edition from BucksAnywhere.   

Please watch this video [How to Create Class and Use Case Diagrams using Visual Paradigm](https://www.youtube.com/watch?v=_eiKjYQ99ZM&feature=youtu.be&ab_channel=DerekPeacock)

*The student must replace this UML diagram with their own class diagram!*

![UML: Class Diagram](https://github.com/BNU-CO452/BlueJ-Apps/blob/master/images/Class%20Diagram1.jpg)   
## Testing

### Black Box Testing (10 marks)
*The student must complete the following black box tests.  The actual product name and id can be changed*
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|
| 01 | Print products | "print" | 10 Products printed |  | |
| 02 | Quit App | "quit" | Application ends |  | |
| 03 | Add Product | "add", new ID and name | Product added |  | |
| 04 | Add Product | "add", existing ID | Error Message |  | |
| 05 | Remove Product | "remove", existing ID | Product Removed |  | |
| 06 | Remove Product | "remove", non-existing ID | Error Message |  | |
| 07 | Add Product<br/>(blank name) | id = 116,<br/> name = "" | Error Message |  | |
| 08 | Remove Product | id = 113| Product removed |  | |
| 09 | Remove Product<br/>(invalid ID) | id = 203| Error Message |  | |
| 10 | Print All Products | Print Chosen | 4 products listed |  | |
| 11 | Deliver Product | id = 112,<br/> amount = 8 | quantity = 8 |  | |
| 12 | Deliver Product<br/>(-ve amount) | id = 112,<br/>amount = -4 | Error Message |  | |
| 13 | Sell Product | id = 112,<br/> amount = 2 | quantity = 6 |  | |   
| 14 | Sell Product<br/>(> stock) | id = 112,<br/> amount = 10 | quantity = 0 |  | |   
| 15 | Sell Product<br/>(-ve quantity) | id = 112,<br/> quantity = -2 | Error Message |  | |   
| 16 | Search Product | name = "Samsung" | 1 Product Listed |  | |
| 17 | Low Stock | amount = 2 | 3 Products Listed |  | |

*Rename should have been added, and rename with a blank name*

*The student must provide a link to a text file recording (or recordings) of this testing from a terminal window*   

[Tests 1 to 7.txt]()   
[Tests 8 to 17.txt]()   

## Evaluation (10  Marks)
*Imagine that Amazon were considering switching to use your java application, name the 5 most important features that you would need to add in order for it to be useable to Amazon*
1. Feature/Improvement/Limitation
2. Feature/Improvement/Limitation
3. Feature/Improvement/Limitation
4. Feature/Improvement/Limitation
5. Feature/Improvement/Limitation
