# 5590 PYTHON AND DEEP LEARNING PROGRAMS

## LAB ASSIGNMENT-1

KARTHIK GUNDALAPALLI

SANTOSH GANDHI DIDDI

MOURYA PRAHARSHA BOBBILI



### INTRODUCTION


### OBJECTIVE
THE OBJECTIVE OF THIS LAB ASSIGNMENT IS TO PRACTICE TUPLES,LISTS, STRINGS, CLASSES, CLASS-BEHAVIOR, BEAUTIFUL-SOUP
 LIBRARIES

### METHODS
Following are the problems given in lab assignment, screenshots of code and output are shown below 

**1) Write a program that computes the net amount of a bank account based a transaction log from console input.** 

**Work-Flow:** In this we need to input the console with the required type of transaction and the amount and the program needs to output the balance after the transaction. In this program the user can input W for withdrawal and D for deposit and then the amount. In this we used the split operator to split the input into type of transaction and then the amount. The amount is then converted into int type and then the transaction is processed based on the type of transaction inputted.

**Code:**

![](https://github.com/dsantosh1111/python/blob/master/lab1/1.png)




**Output:**

![](https://github.com/dsantosh1111/python/blob/master/lab1/2.png)



**2) Create a dictionary with keys as names and values as list of (subjects, marks) in sorted order.**

**Work-Flow:**
In this we have tuples with students names and their marks in each subject. We need to create a dictionary which has the students name and marks of all subjects with his name. So, in this we use setdefault() function for the dictionary. This function returns the value of the key if it is available or creates a new key. So, all marks with same key are assigned to the same student or creates a new key if a new key is inputted.

**Code:**

![](https://github.com/dsantosh1111/python/blob/master/lab1/3.png)


**Output:**

![](https://github.com/dsantosh1111/python/blob/master/lab1/4.png)


**3) Consider the following scenario. You have a list of students who are attending class "Python" and another list of students who are attending class "Web Application".Find the list of students who are attending both the classes.Also find the list of students who are not common in both the classes. Print the both lists. Consider accepting the input from the console for list of students that belong to class “Python” and class “Web Application”.**

**Work-Flow:** In this we use and operator "&" between the lists to to get the list of students who go to both the subjects and use union function on students who go only for python and only for web lists to the list of students who don't have both the subjects in common. And at last we run a while loop to get the required list of students going to python or web.

**Code:**

![](https://github.com/dsantosh1111/python/blob/master/lab1/5.png)


**Output:**

![](https://github.com/dsantosh1111/python/blob/master/lab1/6.png)

**4) Given a string, find the longest sub-string without repeating characters along with the length.**

**Work-Flow:** In this we need to find the longest sub-string present in a given string without repeating characters along with its length. This can be done as shown below:

**Code:**

![](https://github.com/dsantosh1111/python/blob/master/lab1/7.png)

**Output:**

![](https://github.com/dsantosh1111/python/blob/master/lab1/8.png)

**5) Write a python program to create any one of the following management systems.
     1. Airline Booking Reservation System (e.g. classes Flight, Person, Employee, Passenger etc.)
     2. Library Management System(eg: Student, Book, Faculty, Department etc.)
         Prerequisites: a. Your code should have at least five classes b. Your code should have _init_ constructor in all 
         the classes c. Your code should show inheritance at least once d. Your code should have one super call e. Use of 
         self is required f. Use at least one private data member in your code g. Use multiple Inheritance at least once 
         h. Create instances of all classes and show the relationship between them**

**Work-Flow:** All the requirements can be seen in the program code below:

**Code:**

![](https://github.com/dsantosh1111/python/blob/master/lab1/9.png)

![](https://github.com/dsantosh1111/python/blob/master/lab1/10.png)

**Output:**

![](https://github.com/dsantosh1111/python/blob/master/lab1/11.png)

**6) Program a code which download a web-page contains a table using Request library, then parse the page using Beautiful soup library. You should save the information about the states and their capitals in a file.**

**Work-Flow:** In this we need to parse the given website to get the required names or data from the website. In this case we have a wikipage and the output needs to be the list of states in a table in the page. so when we inspect the site we can see that all the names of states are in th tags so we find them all and save them to a file to get the required output. this can be done using find_all function imported from beautiful soap 4.The following are the respective code and outputs:

**Code:**

![](https://github.com/dsantosh1111/python/blob/master/lab1/12.png)

**Output:**

![](https://github.com/dsantosh1111/python/blob/master/lab1/13.png)

![](https://github.com/dsantosh1111/python/blob/master/lab1/14.png)