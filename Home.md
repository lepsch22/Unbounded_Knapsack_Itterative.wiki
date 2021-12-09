### Problem Statement
This problem had multiple parts. The first part was to design an algorithm that would take in a list of food items and each food item would have an enjoyment value, each food item has a weight, and finally a capacity of your stomach. The algorithm would then find the most optimal way for you to enjoy thanksgiving by eating the most optimal foods for their weight. The optimal value would be given to the user as a double, as a representation of their enjoyment. Then we needed to show what food items were eaten to get the optimal enjoyment.

### Developer Documentation
The structure of this program consists of a driver program, a test Junit, and the algorithm class.

To get the user input of a selection of food and enjoyments, which will be dove into later in User documentation[ThanksGivingDriver](https://class-git.engineering.uiowa.edu/swd2021fall/blepsch_swd/-/blob/master/oral_exam2/S36_Thanksgiving_Hard/src/ThanksGivingDriver.java). 

Then we have a JUnit test which tests the given test methods. [ThanksGivingTest](https://class-git.engineering.uiowa.edu/swd2021fall/blepsch_swd/-/blob/master/oral_exam2/S36_Thanksgiving_Hard/src/ThanksGivingTest.java).

Finally we have the most important class [ThanksGivingAlgorithm](https://class-git.engineering.uiowa.edu/swd2021fall/blepsch_swd/-/blob/master/oral_exam2/S36_Thanksgiving_Hard/src/ThanksGivingAlgorithm.java). 


**ThanksGivingAlgorithm()** in the [ThanksGivingAlgorithm](https://class-git.engineering.uiowa.edu/swd2021fall/blepsch_swd/-/blob/master/oral_exam2/S36_Thanksgiving_Hard/src/ThanksGivingAlgorithm.java). This method has everything going on inside of it, in terms of calculating everything needed. Because this problem is a unbounded knapsack problem we will use dynamic programming. First we have 4 parameters to pass in. The weight, name, and enjoyment of foods and the stomach capacity. First we create the matrix where we will keep track of all enjoyment values given each capacity in increments of 1. SO if we have a capacity of 30 it will be 1,2,3,4,...,30 for the amount of columns then for the rows we will have each food. What is important about this matrix is for each row in the same column we check to see if the previous row value is greater than the one we currently have. The actual value stored in there is a product from this equation `Math.max(WEC[i - 1][j], WEC[i][j - weight[i-1]] + enjoy[i-1])` . What this equation does is if the weight of our food item is greater than the capacity then use this equation. The first part is checking the previous row value. The second part takes the valueOf((capacity - the weight of the current item) + (enjoyment of the current item)). if the algorithm does not make sense there are many YouTube videos on it. While this is going on we are also keeping track of when we use a food item. When we find that we can add a new food item we will add it to a matrix made the same we and traversed the same way as the enjoyment matrix. Finally after we traverse both matrices the last row last column output will hold our answers. The optimal enjoyment is just printed out, and then the string that contains the foods used is then converted to a user friendly string that shows the amount of each food.





_Below is the UML layout of the module structure._

![uml_diagram](https://class-git.engineering.uiowa.edu/swd2021fall/blepsch_swd/-/raw/master/oral_exam2/S36_Thanksgiving_Hard/UML%20Diagram.png)


### User Documentation
The user will be injecting a lot of input into the driver class. The user will be asked a series of questions. First they will be asked for their stomach capacity, which needs to be an int or else the matrix method would have to be redone. Secondly they will be asked what is their food? The user then will input a food as a string. Next for that piece of food the user entered they will then bae asked they will be asked an enjoyment level which will need to be a double value entered by the user. The user then will be asked the weight of the food that they typed in, this also needs to be an int value or else the matrix will not traverse. The user will continue this process until they type quit after completing a food item. The user then will be given an optimal enjoyment, and then give the quatity of each food consumed for optimal enjoyment.

### Java Docs
[Click here to view Java Docs](http://localhost:8000/blepsch_swd/oral_exam2/S36_Thanksgiving_Hard/doc/ThanksGivingAlgorithm.html)

### Source Code
[Click here to view source code](https://class-git.engineering.uiowa.edu/swd2021fall/blepsch_swd/-/tree/master/oral_exam2/S36_Thanksgiving_Hard/src)