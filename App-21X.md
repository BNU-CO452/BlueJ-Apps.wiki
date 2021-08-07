# App212: Ticket App
### Description
This app is a simple simulation of a ticket machine where the user can enter money as coins and is able to purchase a ticket. 
### Requirements
Edit your copy of **App02-ticketmachine** as a starting point and make it more realistic creating a separate Ticket class and modifying the TickeApp so that it offers a choice of tickets to three local train stations
1. Aylesbury costing £2.20
2. Amersham costing £2.30
3. High Wycombe costing £3.30</br>
### Features
1. Each ticket should have a destination, a price and the date/time purchased.  
2. The TicketApp should Print a list of all three available Tickets and their details
3. The user should be able to select one of the available Tickets to purchase
4. Change the addMoney() method so that so that a user can only pay for the ticket by inserting 10p, 20p, £1.00 and £2.00 coins.  
5. After each coin is inserted the app should display the amount of the coin entered and the current overall balance.
6. When sufficient money has been inserted the user should then be able to print out the selected ticket.
7. The printed ticket details should include destination, cost and date/time purchased as well as any remaining balance.
8. At any point the user should be able to get a refund of the remaining balance.
9. The user should also be able to obtain a ticket using Tap & Pay.
### Required Testing
There are three ways to simulate the user inserting coins into a ticket machine, you only need to implement one way.
Make sure that your tests include trying to purchase a ticket with too little money inserted, and also with too much money inserted.  Show that any excess balance can be refunded.  Use the terminal window to record your tests.
### Design
![App02 Class Diagram](https://github.com/BNU-CO452/BlueJ-Apps/blob/master/images/App02-classes.jpg)
### Additional Java Concepts
YOU CAN GET A FIRST CLASS MARK (100%) FOR FUNCTIONALITY WITHOUT USING THE CONCEPTS BELOW IN App02.  
However the following concepts are a better way of implementing some of the TicketMachine's functionality, and if used will gain you up to and additional 20%, although 100% is still the maximum mark.
#### Constants
Whenever you have values in a program that are not going to be changed, it is better if they are defined as constants, in Java that can be done by defining them as **static final**
~~~java
  public static final Ticket AYLESBURY_TICKET = new Ticket("Aylesbury", 200);
~~~
This concept is not introduced until Chapter 5 in BlueJ, and you can use a private variable instead.  In the next Chapter 3 they use literals, 60 and 24.  Although in this case they may be instantly recognised, constants like MINUTES_IN_HOUR and HOURS_IN_DAY make the program clearer and easier to read.
#### Dates
There is a Date data type in Java in the java.util package which can be used as shown below, but for simplicity you can simply use a String e.g. "15/Sep/2020" as this concepts is not covered in BlueJ.
~~~java
    import java.util.Date;
    ...
    private Date today = new Date();
~~~
#### Enumerations
Whenever you have an element of data that only has a limited range of values, an enumeration is the best way to go.  So for example you could define Coin as where P10 has a value of 10, and P20 a value of 20.  Without the values in parentheses the values are numbered 0,1,2,3 etc.
~~~java
    public enum Coin
    {
        P10 (10),
        P20 (20),
        P100 (100),
        P200 (200);

        private final int value;

        private Coin(int value)
        {
            this.value = value;
        }

        public int getValue()
        {
            return value;
        }
     }
~~~
This concept is introduced in Chapter 6 of BlueJ

## Testing
*To be completed by the student*

*This image is to be replaced by a similar image taken by the student*

![Object Bench Image](https://github.com/BNU-CO452/BlueJ-Apps/blob/master/images/App211g.jpg)

## Testing
The tests can be completed using the BlueJ object-bench and recorded in the terminal window as a text file.
The text file should be stored in the repository, and a link to that file added here.

<em>To be added by the student</em>

[Link to the Terminal Window Printout of all Tests]()
## Evaluation
A list of 5 possible limitations of its functionality or improvements that could be made to this application to make it more useful

<em>To be Added by the student</em>
