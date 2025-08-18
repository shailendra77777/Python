What is Python ?
-> Python is a programming language created by "**Guido Van Rossum**" in 1991.
-> It is also a Platform independent language. (It can run on any platform like- Mac, Linux, Windows, etc...).
-> It runs on "Intrepreter System".(That means we can execute the code as soon as its written).
-> It has a simple synatx as English Language.
-> It has a Identation(relies on identation using white space to define scope).
-> Used for :- 
          i.Web Development
          ii.Software Development
          iii.Machine learning
          iv.Data Science
          v.Mathematics
          vi.System Scripting
Note:- " Identaion is very important in python as it uses identation to incidcate a block of code ".
>> First Code:
     print("Hello World").
>> To check version of Python we use
     import sys
     print(sys.version)
Example: if 5>2
            print("5 is greater then 2")
here we need atleast one space to be left after the if condition, or it will throw the syntax error.


Comments : 
-> Pyhton has commenting capability for in code documentation.
-> It starts with #
Example : # This is a comment.
Comments can be used to :-
      > Explain the code.
      > Used to prevent the execution when testing the code.
      > Can make the code more readable
      > Comments can be placed at the end of the line and python will ignore it.

Multi Line Comments:
-> Python does not really have any syntax for multi line commenting.
-> We can also use " " " Python........" " " to make it as a comment.

Variables:
-> Variables are not nothing but a containers. Container to store a value.

Note: Python has no command to declare a variable.

-> Variable is created the moment once you assign a value to it.
Example: x=7
         x='MSD"
         print(x)
->The data type can be changed once we assign it to a variable.
Exapmle: x=5
         x="Om"
         print(x) # here it will print the string value not the Int.

-> If someone wants to specify the data type it can be done by "Casting".
Example: x=str(3)
         x=int(3)
         x=float(3)

> To get the type of data type we need to use "TYPE" function.
Example: x=9
         y="MSD"
         print(type(x))
         print(type(y))
Note: String type can be declared to variable using either '' or "".

Note: " ** Variable names are case sensitive ** "
Example : we have A =10 and a = "Home", both are considered as differnt variable.

Variable Name: A variable name can be sinlge alphabet or it can be namke like (carname, place, thing)

RULES FOR PYTHON VARIABLES

>> Variable name start with letter or an underscore.
>> A variable name cannot start with number.
>> A variable can only contain alpha numeric character and underscores (A-Z, 0-9, and _)
>> Variables names are case sensitive.
Example : age, Age, AGE are 3 different variables.
>> A variable name cannot be of "Python Keyword".

Note: Variables are case sensetive.

Multi Words Variable Names
-> Variable names with more then one word are difficult.
therefore we have 3 diiferent techniques which can make them readable.
   i. Camel case
   ii. Snake case
   iii. Pascal case

Camel Case:-
-> Each word expect the first starts with capital letter.
Example: myVariableName = 'MSD'.

Pascal Case:-
-> Each word start with Capital letter.
Example: MyVariableName = 'MSD'

Snake Case:-
-> Each word is seperated by "underscore".
Example: my_Variable_Name = 'MSD'

  
