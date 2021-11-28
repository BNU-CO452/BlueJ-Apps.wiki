# Using IntelliJ IDE

## Educational Use
JetBrains offers IntelliJ Ultimate edition for free to university students and teachers.  
     
[Download and Install Ultimate Editions](https://www.jetbrains.com/idea/)    

[JetBrains for Education Students/Teachers](https://www.jetbrains.com/education/)

## IntelliJ and Git/GitHub

IntelliJ has Git built in, and you could create a new GitHub repository, and use IntelliJ
to commit and push/pull your changes without GitHub Desktop.

However the simplest and easiest way is to create a new IntelliJ project inside your 
BNU-CO452/BlueJ-Apps21 repository.

![New Project](https://github.com/BNU-CO452/BlueJ-Apps/blob/master/images/IJ-Zuul-Project.jpg)

The resulting folder structure should look like:-
![Folder Structure](https://github.com/BNU-CO452/BlueJ-Apps/blob/master/images/IJ-Folders.jpg)

## Console Foreground & Background colours
There are a set of ANSI escape codes that work in the IntelliJ console window to change
the font colour and the background colour between a range of colours.  For example
~~~java
    public void setColours()
    {
        System.out.print(ConsoleColours.ANSI_BG_YELLOW);
        System.out.print(ConsoleColours.ANSI_BLUE);
    }
~~~
![](https://github.com/BNU-CO452/BlueJ-Apps/blob/master/images/IJ-ConsoleColours.jpg)    

[Here is the ConsoleColours class](https://github.com/BNU-CO452/BlueJ-Apps/blob/master/ConsoleColours.java)

## General Appearance
You can change themes between dark and light, and also alter the font used
in the IDE (apart from the editor which has a separate font)
![Appearance](https://github.com/BNU-CO452/BlueJ-Apps/blob/master/images/IJ-Appearance.jpg)

## Editor Font
In **Editor > General**, you can enable the mouse wheel + ctrl key to Zoom in/out as well as change the default
**Editor Font** size.

![Editor Font](https://github.com/BNU-CO452/BlueJ-Apps/blob/master/images/IJ-EditorFont.jpg)
## Code Style Settings
IntelliJ has a large range of settings that can be updated, including Code Style.     
The Java code style adopted by this module is based on maximum readability rather than
being consise.  
### Open Brace on Next Line
Please update the settings for braces so that the open brace is on the start
of the next line.
![Braces Style](https://github.com/BNU-CO452/BlueJ-Apps/blob/master/images/IJ-CodeStyle.jpg)
### else on Next Line
By default an else is placed on the same line as the close brace of the if.
For this module the else needs to be on a separate line.
![Else Style](https://github.com/BNU-CO452/BlueJ-Apps/blob/master/images/IJ-CodeStyle2.jpg)