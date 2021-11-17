# Assignment 11 - Classes
## Clock
### We’ll use our skills to create a clock class that can keep track of hours, minutes, and seconds. Then you should be able to create an instance with values for hours, minutes, and seconds. You’ll want to make a new class with a __init__ method. You’ll want to set the attributes for an hour, minute, and second in the init.
![image 1](https://github.com/SethDunfield/CS101L/blob/main/wiki_images%2011/class%20and%20constructor%20SS.JPG)
## tick method
### Create a tick() method for the clock.  When tick gets called, it should increment the # of seconds.  If the number of seconds is 60 or over, then then we increment the number of minutes and set seconds to 0.  If the number of minutes gets set to 60 or over, then we increment the hours.
![image 3](https://github.com/SethDunfield/CS101L/blob/main/wiki_images%2011/tick%20method%20SS.JPG)
## __str__ method
### Create a string override method so that the hour, minute, seconds output with a nice 24-hour format style.  It should output as 02:10:15 for the example above.  In order to output leading zeros, you can use .format like below.
![image 2](https://github.com/SethDunfield/CS101L/blob/main/wiki_images%2011/__str__%20method%20SS.JPG)
## Clock Program
### Using the clock class we've built create a program to ask a user for hours, minutes and seconds, and create a clock based on that.  Then write a loop that calls tick() once a second and then sleeps for a second.  Use the time module to sleep.  Try the example below for using time.
![image 4](https://github.com/SethDunfield/CS101L/blob/main/wiki_images%2011/main%20SS.JPG)
## Output 1
![image 5](https://github.com/SethDunfield/CS101L/blob/main/wiki_images%2011/Output%201%20SS.JPG)
## Output 2
![image 6](https://github.com/SethDunfield/CS101L/blob/main/wiki_images%2011/Output%202%20SS.JPG)
## Output 3
![image 7](https://github.com/SethDunfield/CS101L/blob/main/wiki_images%2011/Output%203%20SS.JPG)