# Assignment 13 - Unit Testing
## Unit Testing
### Automated testing is an important skill for developers. You can easily run a multitude of tests to make sure your functions and classes work as intended. As you add functionality it will give you the peace of mind to know you haven’t broken anything.
## Grades.py: Total function
### Create a function called total that takes a parameter called values that is a list of numbers and returns a float value, which is the total of all the numbers in the list that is passed.
### ![image 1](https://github.com/SethDunfield/CS101L/blob/main/wiki%20Images%2013/total%20SS%201.JPG)
## Grades.py: Average function
### Create a new function in Grades called average that takes a parameter called values that is a list of numbers and returns a float value. The return value is the average of values passed. Average is the sum of all the values divided by how many values are in the list.
### ![image 2](https://github.com/SethDunfield/CS101L/blob/main/wiki%20Images%2013/average%20SS%202.JPG)
## Grades.py: Median function
### Create a function in Grades called median, this will return the median value of a list. The median value is the middle value when the numbers are sorted.
### ![image 3](https://github.com/SethDunfield/CS101L/blob/main/wiki%20Images%2013/median%20SS%203.JPG)
## Grades.py: Main
### ![image 4](https://github.com/SethDunfield/CS101L/blob/main/wiki%20Images%2013/main%20of%20Grades%20SS%204.JPG)

## Assignment13_Grades: Test Total
### Create another python program that we’ll use to test our function with different values. Put it in the same directory and name it Assignment15_Grades.py. Try changing the name of the method from test_total_returns_total_of_list to total_returns_total_of_list.  Run it again.  Notice that it didn’t run any tests. The method inside of our class has to start with test at the beginning of the name.  Otherwise, unittest won’t call it a test. Write another method called test_total_returns_0, which tests that total will return a zero when passed a list with no items.   Grades.total([])
### ![image 5](https://github.com/SethDunfield/CS101L/blob/main/wiki%20Images%2013/test_total%20SS%205.JPG)
## Assignment13_Grades: Test Average
### Create a test called test_average_one that will test that average returns 5.33333 when passed the list 2, 5, 9.  Since the average may return a float, it makes it hard to test for the exact value.  Recall that 0.3 doesn’t equal 0.1 + 0.2 in python, since 0.30000000000000004. Create another test called test_average_two that checks to make sure when passed [2, 15, 22, 9] returns something 4 decimals close to 12.0000. Create a new test called test_average_returns_nan that tests that the average returns math.nan when average is passed a list with no items in it.
### ![image 6](https://github.com/SethDunfield/CS101L/blob/main/wiki%20Images%2013/test_average%20SS%206.JPG)
## Assignment13_Grades: Test Median
### Write 2 tests in the test module.  One for each of the above examples in parts a and b. What happens when we call median with an empty list? We need to write a test to make sure that median raises a ValueError when passed an empty list.  Add the following to your new test function. Make sure you test your new exception by removing the raise ValueErrorand if statement to see if your test function reports a failed test.
### ![image 7](https://github.com/SethDunfield/CS101L/blob/main/wiki%20Images%2013/test_median%20SS%207.JPG)
## Assignment13_Grades: Main
### ![image 8](https://github.com/SethDunfield/CS101L/blob/main/wiki%20Images%2013/main%20for%20testing%20SS%208.JPG)