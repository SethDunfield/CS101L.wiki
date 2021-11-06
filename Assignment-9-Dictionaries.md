# Assignment 9 - Dictionaries
## Kansas City Police Crime Data
### This week you’ll read in a data file containing crime information for 2019. You will need to create the functions given below with the function signature given.  Function signature means the definition of the name of the function as well as any parameters and return values. There will again be a unit test file to assist you. Each one will also show an example in the shell. Once you write a function you can just hit F5 and then call the function from the shell to test it with different values. 
### You can open the csv files in excel to view them as rows and columns, but make sure you don’t save any changes. You can also open the file in a text editor to see how it is actually stored character by character.
## month_from_number
### The month_from_number function takes an integer as a parameter and returns a string.  The parameter is expected to be 1 to 12 and returns the string result for the month.  The list of months is January, February, March, April, May, June, July, August, September, October, November, December.

## read_in_the_file
### The read_in_file function takes a filename as a string and returns a list of lists of the contents.  Each sublist is a row from the file.  The file is expected to be a comma-separated value.   You’ve been given 3 files with comma-separated values.

## create_reported_date_dict
### The create_reported_date_dict function takes a list, which is the list of lists returned from the read_in_file function above, and returns a dictionary where the key is a date of the year found in index 1, and the value is how many times a crime occurred on that data as read from the file.

## create_reported_month_dict
### The create_reported_month_dictfunction takes a list, which is the list of lists returned from the read_in_file function above and returns a dictionary where the key is the month of the offense, and the value is how many times a crime occurred on that data as read from the file.

## create_offense_dict
### This function takes a list, again it is the list returned from the read_in_file function and returns a dictionary where the key is the offense (Arson, Burglary, etc)and the value is how many times that offense occurs. The offense is column index 7.

## create_list_dict
### Takes a list, which is the list of lists returned from the read_in_file function and returns a list of offenses that occurred in the file.

## create_offense_by_zip
### This function takes a list, again it is the list returned from the read_in_file function and returns a dictionary where the key is the offense (Arson, Burglary, etc) and the value is another dictionary. This sub dictionary has a key for the zip code and a value that is how many times this offense occurs in this zip code. In the example below, the vehicular offense occurred in zip code 64161 once and in 64125 once.  Arson occurred in zip code 64161 once. The offense is column index 7, and Zipcode is column index 13.

## month_highest_crime
### Takes in the list of lists and returns the month with the highest number of crimes and the number of total crimes for that month.

## offense_highest_crime
### Takes in the list of lists and returns the offense with the highest number of crimes and the number of total crimes for that offense.

## The Final Program
### The program should ask the user for the file, use a try-except so if the read_in_file function throws an error you can loop and ask for a filename again.  It should then output the month that has the highest crime rate.  The offense that occurs the most, and then asks for an offense and output a formatted report of the zip code and how many times that offense occurs in that zip code.  It should use the dictionaries created from the functions already given.

## Output1 - CrimeDataSmall.csv

## Output2 - KCPD_Crime_Data_2019 copy.csv

## Error Output