Why we need to study algorithms?

The question is answered by solving two problems 
1. computing Fibonacci Series and 
2. computing Greatest Common Divisor(GCD)

First we will solve the problem using naive methods, and then we will solve the same problems using good algorithms. You will see a great improvement in the time taken and memory utilized for the computation.

What is Fibonacci series?  
https://www.mathsisfun.com/numbers/fibonacci-sequence.html

**Naive Algorithm:**  
For example, if we want to compute 6th Fibonacci number:

1st step -> In order to compute 6th Fibonacci number - we need to compute 5th Fibonacci number and 4th Fibonacci number  
2nd step -> In order to compute 5th Fibonacci number - we need to compute 4th Fibonacci number and 3rd Fibonacci number  
3rd step -> In order to compute 4th Fibonacci number - we need to compute 3rd Fibonacci number and 2nd Fibonacci number  
4th step -> In order to compute 3rd Fibonacci number - we need to compute 2nd Fibonacci number and 1st Fibonacci number   
5th step -> In order to compute 2nd Fibonacci number - we need to compute 1st Fibonacci number and 0th Fibonacci number   

If you observe the above algorithm we end up computing 2nd Fibonacci number 3 times, similarly we end up computing same nth Fibonacci number multiple times. Hence, this is not the efficient way to solve this problem.

Efficient Algorithm:
To calculate 6th Fibonacci number:
As the sequence flows like this - 0 1 1 2 3 5

0th Fibonacci number will always be 0 and
1st Fibonacci number will always be 1 and
2nd will be the sum of 0th Fibonacci number and 1st Fibonacci number
3rd will be the sum of 2nd Fibonacci number and 1st Fibonacci number and so on

 
