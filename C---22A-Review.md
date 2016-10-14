￼￼￼￼￼￼￼￼#22A REVIEW WORKSHOP
By: Anh Pham
Edit: Ye Eun Myung
 
￼￼￼￼￼￼￼￼￼￼￼￼#WHAT WILL BE COVERED?
• Vital concepts learnt in Beginning C++ 
• Good coding manner
 
#￼￼￼￼￼￼￼￼￼￼￼￼WHAT TO EXPECT
￼1) Typical format 
 
2) If 
 
3) Comparison  
 
4) Loops   
 
5) Function  
 
6) Array 
 
7) How to comment and describe function 
 
  
#You already know C++? Then Try Challenge Questions!
￼￼￼￼￼￼￼￼￼￼￼￼CHALLENGE 1: ROCK PAPER SCISSORS
• Level: Easy – intermediate 
 
• How to:
 
• Entertain other people with the classical game “rock – paper – scissors” with a computer. User will choose 1 option (rock/paper/scissors) and computer will randomly throw out 1 option (rock/paper/scissors). Declare the winner.
 
• Ask user if they want to play again. If yes, play again; otherwise, exit program.
 
CHALLENGE 2: KENO GAME
￼￼￼￼￼￼￼￼￼￼￼￼• Level: Hard
 
• How to:
 
• Allow people to choose 15 numbers of their choice
 
• Create 20 numbers randomly, such that no number is repeated.
 
• Compare first and second step to see how many number are the same • If there are more than 7 number, they win

#TYPICAL FORMAT
	#include <library> 
	using namespace___;
	int main() {
		return 0;
	}
#if statements
	if (expression) // x < 5 statement; //do something
	else if (expression 2) statement;	
	else if (expression 3) statement;
	.
	. else
	statement;
#￼￼￼￼￼￼￼￼￼￼￼￼COMPARISON
 `>`
 `<`
 `||`
 `>=`
 `<=`
 `==`
 `!=`
 `&&`
 `!`
 
￼￼￼￼￼￼￼￼￼￼￼￼- How do you evaluate these 2 expression in C++?
 5< x <40
 
 x< 5 and x>40

- Answers:
	if(x >= 5 && x <= 40) 
		expression = 1;
	else
		 expression = 0;


	if(x<5 ||x>40) 
		expression = 1;
	 else
	 expression = 2;
 
#Loops
￼￼￼￼￼￼￼￼￼￼￼￼• while loop
• for loop
• Nested for loop
 
￼￼￼￼￼￼￼￼￼￼￼￼##WHILE LOOP
	while ( expression ) 
	{ 
		command 1; 
		command2; 
		command3;
	... }
￼￼￼￼￼￼￼￼￼￼￼￼- WHAT IS THE DANGER OF WHILE LOOP Infinite loop. Fix?
 Stopping condition
 
##for loop
	for (init; test; update) {
		command1;
		command2; 
		...;
	}

	for (int counter = 0; counter < size; counter++) {
		command1; 
		command2; 
		...;
	}
 
#FUNCTION
	typeOfReturn functionName(para1, para2, para3) {
		Command1;
		Command2;
		Command3;
	}
 
##Example
	void getInput(double &input) {
		cout << “Enter your input”; 
		cin >> input;
	}

	double getInput() {
		double local;
		cout << “Enter your input”;
		cin >> local;
		return local;
	}
 
￼￼￼￼￼￼￼￼￼￼￼￼#REFERENCE PARAMETER
• Syntax: &variableName
• Changes to reference variable in function are passed back to the variable it refers to
￼￼￼￼￼￼￼￼￼￼￼￼- WARNING:
• Don’t forget to put function prototype before main() if you write function after main()
 
#￼￼￼￼￼￼￼￼￼￼￼￼ARRAY
•Syntax: `typeOfValue arrayName [arraySize]` • Ex: `double doubArr [10]`
• First element in array is `doubleArr[0]`
 
 
# COMMENT – A VITAL CODING MANNER
	/********************************************
	Parameter : string &myString, double value, ...

	Return : none, double, string, ....

	Precondition : condition that must be satisfied before reaching this function so that this function can perform successfully

	Purpose : what it does
	********************************************/
	typeOfReturn functionName(para1, para2, para3) {
		Command1;
		Command2;
		Command3;
	}
 
##Why comment?
You want to comment everything you do because you are working as a team! By doing so, other people will have easier time to catch up with your updated code.
 
Also, when you come back to your code long time later, you will still have an idea of what your code was about!