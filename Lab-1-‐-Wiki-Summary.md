**Goal**
Our primary goal of Lab 1 was to strengthen our abilities in utilizing various features of Python. Such features include formatted printing, loops, conditional statements, functions, and plotting. After finishing all of the tasks within the Colab notebook, we should be able to apply the learned skills to future labs and homework assignments in Computational Physics.


**Overview**
The first task was to fix multiple "Broken" lines of code to test our understanding of proper formatting. This section consisted of mostly simple print statements and calculations that were slightly wrong.

The second task was to create various formatted print statements based on specific criteria. Such print statements included f strings that allowed us to incorporate values into our print statement. Here is an example of a print from this section:
`print(f"my ratio = {myratio:.2f}")`

The third task was to create lists that fulfilled certain requirements. We utilized both strings and integers in our print statements and some were multidimensional. A line of code to create one of these lists can be seen below:
`empty2dlist = [['One', 'Two', 'Three'],[1,2,3]]`

The fourth task was to create loops that performed, usually simple, operations such as loop through a list of numbers and extract all numbers greater than 10. These loops made use of if and else statements to fulfill its objective. An example of a loop can be seen below:
Test whether or not 1/2 is the same as 1.0/2.0
`if (1/2) == (1.0/2.0):
  print("They are equal")
else:
  print("Thery are not equal")`

The second to last task was to create functions that could perform operations such as unit conversion. The function that can be seen below was created to convert a value in feet to miles.
`def feet2miles(feet):
  '''This a function that takes in a distance in feet and returns the equivalent in miles'''

  mile = feet/5280

  return mile`

The last task was to utilize the matplot importation plotting features. More specifically, use functions to gather data and then plot it to analyze results. We were asked to solve a kinematics problem using functions to perform the calculations and then plot the resulting numbers using matplot. The graphs of the data can be seen in the "Important Figures" section. 


**Important Figures** 
There were two important figures from this lab which both came from the plotting section.
![image](https://github.com/collinflint/Computational-Physics/assets/156853956/f0649597-4e4a-4b71-8d90-b813e4a451a4)
The above graphs are the results of how position, velocity, and acceleration are affected in the kinematics problem. These plots were created by using functions to calculate how each were affected over a given time.
![image](https://github.com/collinflint/Computational-Physics/assets/156853956/1fca37b2-5158-4b66-b701-7875f254a14b)
The graphs above depict the behavior of cosine and sin over an interval of 0 to 2pi. The sin plot is in red and the cosine plot is in blue. These plots are important as they depict how mathematical relationships can be visualized in Python. 

