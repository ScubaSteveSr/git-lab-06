## Polymorphism
***
Polymorphism is another name for function overloading. As we discussed in class a program can have several functions with the same name. But each function must have different types or different numbers of formal parameters. For this part of the lab assignment, you need to figure out which function gets called and the order of the functions that gets called manually. The following program has **nine functions** that take different number and different types of parameters and calculate the sum of the numbers passed into the functions.

```c++
#include <iostream>
#include <cstdlib>

using namespace std;

// First sum
int sum(int x, int y);

// Second sum
double sum(double x, double y);

// Third sum
double sum(int x, double y);

// Fourth sum
int sum(int x, int y, int z);

// Fifth sum
double sum(double x, double y, double z);

// Sixth sum
int sum(int a, int b, int c, int d);

// Seventh sum
double sum(double a, double b, double c, double d);

// Eighth sum
double sum(int a, double b, int c, double d, int e, double f);

// Ninth sum
double sum(double a, double b, double c, double d, double e, double f);

int main()
{
	int n1 = 2;
	int n2 = 4;
	int n3 = 6;

	double m1 = 1.5;
	double m2 = 123.45;
	double m3 = 0.56;

	cout << sum(n1, n2) << endl;
	cout << sum(n1, m1) << endl;
	cout << sum(n1, n2, n3, 10) << endl;
	cout << sum(n1, m1, n2, m2, n3, m3) << endl;
	cout << sum(5.5, 6.5, 10.0, 17.0, 4.2, 11.5) << endl;

	return (EXIT_SUCCESS);
}

// First sum
int sum(int x, int y)
{
	return (x + y);
}

// Second sum
double sum(double x, double y)
{
	return (x + y);
}

// Third sum
double sum(int x, double y)
{
	return (x + y);
}

// Fourth sum
int sum(int x, int y, int z)
{
	return (sum(x, y) + z);
}

// Fifth sum
double sum(double x, double y, double z)
{
	return (x + sum(y, z));
}

// Sixth sum
int sum(int a, int b, int c, int d)
{
	return (sum(a, b) + sum(c, d));
}

// Seventh sum
double sum(double a, double b, double c, double d)
{
	return (sum(a, b) + sum(c, d));
}

// Eighth sum
double sum(int a, double b, int c, double d, int e, double f)
{
	return (sum(a, c, e) + sum(b, d, f));
}

// Ninth sum
double sum(double a, double b, double c, double d, double e, double f)
{
	return (sum(a, c, b, d) + sum(e, f));
}
```

1. For the **first** **cout** statement, which **sum** is called? 
First sum
2. For the **second** **cout** statement, which **sum** is called?
 Third sum 
3. For the **third** **cout** statement, which functions are called? In this case, **give the order that the functions are called as well.** 
Sixth -> first for a, b and first for c, d
4. For the **fourth** **cout** statement, which functions are called? In this case, **give the order that the functions are called as well.** 
Eigth -> fourth for a, c, e and fifth for b, d, f -> first for a, c and second for b, d
5. For the **fifth** **cout** statement, which functions are called? **In this case, give the order that the functions are called as well.** 
Ninth -> seventh for a, b, c, d and second for e, f -> second for a, b and second for c, d

## Parameter Passing
***
First, read and understand find_min.cc. Compile and run with **many different sets** of integer values. For example, enter list of numbers with the minimum value at middle, at the end etc.

For the following questions, you will need to make changes, save, and recompile the program as needed.

1. **Explain** what happens if you **remove** the **&** sgn from the getNum function **declaration** (prototype) and the **function heading.** **Do not forget to PUT THE & back before moving on.*** 
It assigns the the getNum to a garbage number and does not change whenever you try to input a new number. 

2. Similarly, **explain** what happens if you remove the **&** sign from the **findMin** function **declaration** (prototype) and the function heading. **Don’t forget to put the & back before moving on the next question.** 
The findMin gets set to the first number you input but then never changes after when you try to input a new min

3. Explain what happens if the change the order of the **actual arguments** in the **function call** 
The findMin gets set to the first number you input but then never changes after when you try to input a new min
```
findMin(minimum, number);
```
to
```
findMin(number, minimum)
```
4. Explain what happens if you **remove the call** to the function **getNum(number)** ; Coment (//) this statement out and run the program to find out the outcome. 
 **Remove the // before moving on to the next question (4 sub 2)** 
	1. **Before** the while loop 
	When you // out the getNum before the while loop the first number you enter is a garbage number

	2. **Inside** the while loop
	When you // out the getNum inside the while loop it results in a infinite loop repeating the number you entered 
5. Identify and write the names of **value and/or reference** parameters in the following functions. Write the word *none* if not applicable.

|                      | getNum | findMin |
| -------------------- | ------ | ------- |
| value parameters     |none|int curNum|
| reference parameters |int &num|int &curMin|
