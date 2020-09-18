# Code Layout
![Naming](https://github.com/BNU-CO452/BlueJ-Apps/blob/master/images/Layout.jpg)

See [Best Practices for Writing Readable Code](https://code.tutsplus.com/tutorials/top-15-best-practices-for-writing-super-readable-code--net-8118)

Although a lot of sources suggest that an open brace { can be left at the end of a line with the close brace } is at the beginning of a new line, I find it is much easier to scan code if the open brace and close brace are aligned at the beginning of lines as shown below.  It also spaces the code out vertically.

SO PLEASE USE THE STYLE INDICATED BELOW.
~~~java
function foo()
{
    if (someThingIsTrue)
    {
        doItNow();
        doItAgain();
    }
    else
    {
        abortMission();
    }
    finalise();
}
~~~