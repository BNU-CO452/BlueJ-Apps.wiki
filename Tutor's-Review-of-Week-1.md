# Code Reviews (Marking)
![Code Review Process](https://github.com/BNU-CO452/BlueJ-Apps/blob/master/images/CodeReview.jpg)  
 
We will start the marking of your Java work in your sessions next week.  It will simulate 
[Best Practices in Code Review. ](https://medium.com/palantir/code-review-best-practices-19e0278001)

All programmers work in teams and from time to time carry out code reviews where one team members code is looked at in detail in a meeting with all team members present.  The purpose is to check that agreed coding standards have been followed, and there are no issues with the code, and that there are no better ways of coding those features.  Any member of the team can suggest improvements.

![Egoless Programming](https://github.com/BNU-CO452/BlueJ-Apps/blob/master/images/EgolessProgramming.jpg)
 
Members of the teams then learn from each other, and help each other improve their coding, it has been referred to as 
[egoless programming](https://medium.com/programming-philosophy/the-10-commandments-of-egoless-programming-89d79b9d73eb). Your team in this case will be those students attending your particular session.  The tutor will open your GitHub Repository and will check  and mark your coding and testing.  He will encourage fellow students to spot how the coding and testing could be improved.  He will ensure that you know the reason If he is unable to award you the maximum mark available.  This way you will receive feedback on your work which you can use to improve next weeks work and the final mark.

Any student may challenge the tutor's decision in the review meeting.  We believe this will help you learn better coding much quicker than in previous years when you did not submit your code until week 7 and would not get the feedback on your work until week 9 at the earliest.

  We appreciate that some students will feel reluctant to have their work on display, but we believe that the benefits are considerable.  As tutors we would encourage students to support each other.  We do not want students making qualitative judgments like **"this code is rubish"**, we would like one student to say to another students **"would it not be clearer to call that object ..."**

So before your next session, please ensure that all your coding and testing has been saved in your GitHub repository.

# Wiki Pages

As we did not have time to demonstrate how to create your wiki pages this week, we will not expect wiki pages in week 1.  Tutors will demonstrate how to create wiki pages in Week 2.

I am thinking that it might be better to put announcements like this one in a wiki page in the repository tempate??  We can then just announce that page in Blackboard as that automatically emails all the students taking the module.

# Extra Java
It is possible to use the same name for an attribute as for a parameter.  To distinguish between the two the attribute name is precede by "this." for example
~~~java
public void addCourse(Course course)
{
    this.course = course;
}
~~~
You would not lose marks for calling the parameter **chosenCourse**