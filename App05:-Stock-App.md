# App05: Product Stock Application (with console based UI)
*Students need to take a copy of this wiki page for their documentation, See [Wiki Documentation](https://github.com/BNU-CO452/BlueJ-Apps/wiki/CO452-Wiki-Documentation) which has a link to a video demonstration*
## Description
This is the first BlueJ application that will offer a user interface so that the application can be run by a user without using the BlueJ Object Bench.  It is based on the Stock Manager which contained a list of products that were being stocked and sold.

This application uses the **StockManager** and **Product** classes from App04 and adds a user interface class **StockApp** and a **Program** class which can be used to run the application without having to create any objects first.

The **InputReader** class is there to assist simple user input in the terminal window sometimes referred to as the console or command window.

![Class Diagram](https://github.com/BNU-CO452/BlueJ-Apps/blob/master/images/appo5-classes.jpg)

## Requirements
### Feature Stage 1 - User Output   
The application should be a standard Java Application with a **Program** class and a main() method which can be used without creating a Program object.
The main() method in the Program class should create a **StockApp** which can print out a simple heading with the name of the application and the author name (you).  It should look something like what is shown below   

![Program Heading](https://github.com/BNU-CO452/BlueJ-Apps/blob/master/images/ProgramHeading.jpg)   
Most methods accesses by the user should include good, clear messages to the user (System.out.println), and any method should print out messages to the use that cover most of the simple mistakes a user could make.  Marks will be deducted for unclear or incomplete messages to the user.
### Features Stage 2 - User Menu
The first feature that is required by the user is to be offered a menu of choices.  The user will enter their choice as a word, and in the first instance the menu can just offer the following choices:-
1. **Add** a new Product to stock list
2. **Print** all the products in stock
3. **Quit** the application
### Features Stage 3 - Additional Features
Once the basic menu is working then extend the menu to offer the following additional features.  You may want to use the **StockDemo** class to add more products to the stock to make testing easier.
1. **Remove** a product from stock list
2. **Deliver** a quantity of product
3. **Sell** a quantity of product
4. **Print** all the products in stock
5. **Search** and print a list of products based on part of the product name
6. **Low Stock** print a list of products whose stock levels are low
7. **Re-Stock** Re-stock all the low stock items up to a set minimum level
8. **Quit** the application
## Program Design
### UML: Use Case Diagram
![UML: Use Case Diagram](https://github.com/BNU-CO452/BlueJ-Apps/blob/master/images/UCD-App05.jpg)

### UML: Class Diagram (10 marks)
There are three main professional IDEs (Integrated Development Environments) for Java:-
1. IntelliJ IDEA
2. Apache NetBeans 12.1
3. Eclipse 
  
They all support Git and GitHub, see.  [What Will Be The Best Java IDE’s in 2020?](https://www.geeksforgeeks.org/what-will-be-the-best-java-ides-in-2020/) or [Best Java IDE 2020 | Most Popular Java IDE](https://hackr.io/blog/best-java-ide)
#### [JetBrains IntelliJ IDEA](https://www.jetbrains.com/idea/) or 
IntelliJ can generate UML Class diagrams from Java code, but unfortunately the free community edition of IntelliJ does not contain that feature. The video below is only 4 minutes and will give you a good idea how diffierent a professional IDE is compared to BlueJ.
[Running IntelliJ IDEA for the first time](https://www.youtube.com/watch?v=c0efB_CKOYo&ab_channel=IntelliJIDEAbyJetBrains)    
#### [Apache NetBeans 12.1](https://netbeans.org/features/index.html)
Netbeans has a Visual Paradigm plugin for UML however you have to have a licence for Visual Paradigm Standard edition or higher.
#### [Eclipse](https://www.eclipse.org/eclipseide/)
Eclipse is free, and has a number of Git and UML plugins that are also free.  I have moved App05 to Eclipse and ran it successfully in Eclipse with only one change to the main method (it requires String [] args as a parameter to main()).  You might like to watch the video below to get a feel for using Eclipse as opposed to BlueJ.  It looks the best choice of IDE which includes reverse engineering of Java to UML.   
[Creating Your First Java Eclipse Project](https://www.youtube.com/watch?v=S37y-BHzTBc&ab_channel=CraigPiercy)
#### JDeveloper by Oracle
This java IDE is freely avialable, and has a built in set of diagrams including Class Diagrams and Use Case diagrams    
[UML and Java Modeling in JDeveloper](https://www.youtube.com/watch?v=cQ4a3L75eJM&ab_channel=ShayJDev)
#### BlueJ Extensions
Please watch this short video (10 mins) on how to extend BlueJ so that it can produce a more detailed Class diagram, however it is difficult to product and has no ability to show the relationships between the classes.  The multi-project workspace extension, is in my view worth installing and I use it all the time.  Similarly adding getter/setters automatically is worth using.    
[Installing BlueJ Extensions Video](https://www.youtube.com/watch?v=x3p01Eh-kTY&feature=youtu.be&ab_channel=DerekPeacock)
#### Visual Paradigm
Visual Paradigm is a full CASE (Computer Aided Software Engineering) tool that can generate code from diagrams and diagrams from code.  Only the Standard Edition and above can create a class diagram from java code.  So you can use that by downloading and installing the 1 month free trial edition.   

Please watch this video [How to Create Class and Use Case Diagrams using Visual Paradigm](https://www.youtube.com/watch?v=_eiKjYQ99ZM&feature=youtu.be&ab_channel=DerekPeacock)

*The student must replace this UML diagram with their own class diagram!*

![UML: Class Diagram](https://github.com/BNU-CO452/BlueJ-Apps/blob/master/images/App05%20Class%20Diagram.jpg)   
## Testing

### Black Box Testing (10 marks)
*The student must complete the following black box tests.  The actual product and id can be changed*
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|
| 01 | Add Product | id = 111,<br/> Name = "Samsung Galaxy S10" | Product added |  | |
| 02 | Add Product | id = 112,<br/> Name = "Samsung Galaxy S20" | Product added |  | |
| 03 | Add Product | id = 113,<br/> Name = "Apple iPhone 11" | Product added |  | |
| 04 | Add Product | id = 114,<br/> Name = "Apple iPhone 12" | Product added |  | |
| 05 | Add Product | id = 115,<br/> Name = "Motorola G9 Plus" | Product added |  | |
| 06 | Add Product<br/>(duplicate ID) | id = 113,<br/> name = "Google Pixel 5" | Error Message |  | |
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

*The student must provide a link to a text file recording (or recordings) of this testing from a terminal window*   

[Tests 1 to 7.txt]()   
[Tests 8 to 17.txt]()   

## Evaluation (10  Marks)

*The student must write a simple evaluation which includes 5 suggested improvements*





