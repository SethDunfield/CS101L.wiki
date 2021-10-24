# Assignment 7 - File Handling and Try Except
## Fuel Economy
### In this lab, we’ll write a program to read through a file containing information about fuel economy and output the results to a file above a threshold that the user gives.  If the user wants to see all vehicles with a combined mpg greater than 50, then your program will output that information to the file of their choosing.  The information is tab-delimited.  When you read a line from the file, the values are separated by the tab character \t.  There are many ways to split this string data.
### Your program will need to ask the user for a minimum fuel economy and be able to handle nonfloat data being entered.  It should continually ask for a correct value.  It should also make sure they don’t enter a value less than or equal to zero or greater than 100.  The program will ask for an input file and should loop until the user gives a valid file that can be opened.  It should also ask for an output file. While a FileNotFoundError won’t be thrown trying to open a file in write mode, it can generate an IOError.
### When writing out to the output file, you should output the Year, Make, and Model left-justified by 40 spaces and the mpg right justified by 10 spaces.
### Your program should also be able to handle an incorrect combinedmpg column as in vehicles2.txt.  When a bad value that can’t be converted is encountered, you should warn the user and give the year, make and model that had the error.
## Open_file Function
![Image 1](https://github.com/SethDunfield/CS101L/blob/main/wiki_images%207/Open_file%20SS.JPG)
## Get_min_mpg Function
![Image 2](https://github.com/SethDunfield/CS101L/blob/main/wiki_images%207/Get_min_mpg%20SS.JPG)
## Main
![Image 3](https://github.com/SethDunfield/CS101L/blob/main/wiki_images%207/Main%20SS.JPG)
## Correct Output using the File: vehicles.txt
![Image 4](https://github.com/SethDunfield/CS101L/blob/main/wiki_images%207/output%20with%20vehicles%20SS.JPG)
## Incorrect Output using the File: vehicles2.txt
![Image 5](https://github.com/SethDunfield/CS101L/blob/main/wiki_images%207/bad%20output%20with%20vehicles2%20SS.JPG)