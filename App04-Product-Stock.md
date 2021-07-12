# App04: Product Stock (due week 7)
## Description
This application models the way that organisations selling products have to keep track of the delivery of products to their warehouse, and the selling of those products to customers and the re-ordering of stock when levels become low.
## Features
You have been asked to create a class called StockDemo that will demonstrate the basic features of the StockManager.  Please keep in mind that the StockDemo class is simply a TEST CLASS and any useful methods should be in either the Product or StockManager classes.  The StockDemo class would be deleted when the application was complete and tested.

SO PLEASE BE CAREFULL WHICH METHODS ARE IN WHICH CLASS.  THERE ARE SOME MISTAKES IN THE STARTING POINT CODE!
See [Single Responsibility Principle again](https://reflectoring.io/single-responsibility-principle/)

The features that the **StockManager** class should be responsible for are:-

1. Adding products.
2. Removing a products (that are to be discontinued).
3. Renaming products.
4. Selling products.
5. Re-stocking products
6. Finding a product
7. Searching for products by name
7. Print the full details of a product given its id.
8. Printing the full details of all the products.
9. Printing a list of all products with limited stock levels.


The **StockDemo** class should demonstrate that the features of the other classes work by:-
 
1. Adding 10 new Products to the StockManager with various quantities in stock between 0 and 8
2. Removing one product and renaming another product
3. Printing a full list of all products.
4. Selling or attempt to sell one item of each product (including an out of stock product).
5. Printing a full list of all products whose stock levels are below a minimum level say 2 items
6. Restocking all products that have less than the minimum level in stock to that minimum level.
7. Printing all products whose name contains a word or phrase

For simplicity you can assume that customer only ever purchase one instance of a product. 

## Design

![Class Diagram to be inserted by the student!](https://github.com/BNU-CO452/BlueJ-Apps/blob/master/images/ProductClasses.jpg)

## Testing
*Details of testing will be added by the student under the following headings*

#### Print All New Products
#### Demonstrate Selling of Products
#### Demonstrate removing and renaming of Products
#### Print All limited quantity Stock Products
#### Demonstrate the Re-Stocking limited quantity stock Products
#### Demonstrate the searching of products by name

## Evaluation of Application
*The application will be evaluated by the student*
