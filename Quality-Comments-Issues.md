There are two forms of commenting, in Java and C#, single line comments and block comments.
## Single Line Comments
These are not normally required, and you will not normally lose marks if you have no single line comments.  There are two possible exceptions where single line comments are required, and marks will be lost if those single line comments are not there
### Indicating units or the range of valid values.
~~~java
    // Distance measured in whole metres
    private int distance
~~~
### Complex algorithms
It is always best to use the simplest approach to solving a problem, when that cannot be avoided then single line comments can be added to help make the code more readable to **coders** who have to maintain the code.
### Unnecessary Comments
Comments that do not add any further information should not be added, for example:-
~~~java
    // Get the name
    public void getName()
    {
        return name;
    }
~~~
Coders will waste valuable seconds reading the comment when the comment does not add to understanding.
### Block Comments
Block comments must be added to every class, and to every method that has 3 or more lines of code.  These comments can be extracted to produce API documentation which can be used by other people who wish to use that code.

See [How to Create Java API Documentation](https://www.developer.com/java/data/how-to-create-java-api-documentation.html)

![Naming](https://github.com/BNU-CO452/BlueJ-Apps/blob/master/images/Commenting.jpg)

