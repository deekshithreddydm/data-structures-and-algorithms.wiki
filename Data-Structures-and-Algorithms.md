## Data Structures
#### What are Data Structures?
In computer science, a data structure is a data organization, management, and storage format that enables efficient access and modification. More precisely, a data structure is a collection of data values, the relationships among them, and the functions or operations that can be applied to the data. (Ref: wiki)

## Complexity Analysis
We can solve a problem in many ways i.e. a problem will have multiple solutions.

#### Are all the solutions equal?
Some solutions will be better than others or some solutions will be lot better than others.

#### What makes one solution better than others?
This is where complexity comes into picture. Better solution will have better complexity.
Complexity means, here we are referring to a very specific computer science concept which can be further divided into two other concepts.
1. Time Complexity
2. Space Complexity

**Time Complexity** is the measure of time taken by the program to run.

**Space Complexity** is the measure of memory used by the program to run.

**Complexity Analysis** is nothing but measuring how fast an algorithm runs and how much memory it takes up.

## Memory
One memory slot can hold 8 bits (1 byte).
A 32-bit number will be stored in 4 back to back memory slots. Similarly for a 64-bit number 8 back to back slots is required.
Most significant byte is stored to the left of the memory slots.

In order to store a list of three 32-bit numbers say [1, 2, 3], we need 4 back to back memory slots for each number and in total we need 12 back to back memory slots.

Even the variable or pointer is stored in a memory slot and it stores the memory address of the actual memory slots it is pointing to. 

## Big O Notation - O(n): 
Is used to denote the efficiency of the code.

#### Time Complexity:
Since the time taken depends on size of the input in many cases, we cannot measure time complexity in seconds or milliseconds.

It is the measure of an algorithm speed as the size of the input to the algorithm increases. We care measuring how fast an algorithm runs as the size of the input increases.

**O(1):** If the execution time of a function remains constant irrespective of the size of the input data, we denote the time complexity as O(1). Meaning it is constant.

Ex: reading an element from the list by using index, whatever may be the size of the list computer can read a particular element from the list instantly.

**O(N):** Linear time complexity - As the size of the input increases, the execution time increases linearly.

#### Space Complexity:

### Calculating time efficiency using Big O Notation:
Example 1
We iterate over every `manatee` in the `manatees` list with the for loop. Since we're given that `manatees` has n elements, our code will take approximately O(N) time to run.

Example 2
We look at two specific properties of a specific `manatee`. We aren't iterating over anything - just doing constant-time lookups on lists and dictionaries. Thus the code will complete in constant time irrespective of the size of the input: O(1).

Example 3
There are two for loops, and nested for loops are a good sign that you need to multiply two run times. Here, for every `manatee`, we check every property. If we had 4 `manatees`, each with 5 properties, then we would need 5+5+5+5 steps. This logic simplifies to the number of `manatees` times the number of properties, or O(NM).

Example 4
Again we have nested for loops. This time we're iterating over the `manatees` list twice - every time we see a `manatee`, we compare it to every other `manatee's` age. We end up with O(NN), or O(N^2) (which is read as "N squared").

Throughout the course, you can reference the [Big-O Cheat Sheet](https://www.bigocheatsheet.com/) to keep track of time complexities for many of the algorithms and data structures we study.

If the Big-O Notation is denoted as O(2N^2+N+1) we can ignore 1 from the notation since as N tends to infinity, the value of 1 will become insignificant and negligible similar logic applies to N as well. Also 2 in 2N^2 is a constant and which will not change as the N increases so we can ignore 2, hence the final notation will be O(N^2).

### Big-O Notation order of complexity:

O(1) < O(log(N)) < O(N) < O(N log(N)) < O(N^2), O(N^3), O(N^4) < O(2^N) < O(N!) 

Big-O notation refers only the worst case complexity.

If the Big-O notation is something like O(M^2+N), we will not ignore N in this case, since M and N are two different variables and it always depends on size of the respective elements. Say suppose if M=2 and N=10, in this case, N > M and hence we cannot ignore N in the notation.

## Logarithm:
In computer science we always deal with binary logarithm which is log to the base 2. If we don't specify the base to the log, it means it is base 2. 

16 = 2^4, if we double the left hand side value 32 the exponent of 2 will increase only by 1.

Similarly, to find the largest number of 16 elements array, we do it in 4 iterations and if we double the number of elements to 32, we can the find the largest in 4+1 = 5 iterations or operations.

log(16) base 2 = 4, log(32) base 2 = 5

## Arrays:

### 1. Static
* The length of an array is predefined and cannot be changed. 
 
* Say, we need to store an array of 64-bit numbers of length 3. For each number it requires 64/8 = 8 bytes = 8 memory slots. In one memory location we can store 8 bits. For the complete array it requires 8*3 = 24 back to back memory locations.  

* Array = [1, 2, 5]. Suppose we want to read the value with index 2, system knows the first memory address of the array (say for example memory address = 3) and it will add 2*8 = 16 => 3+16 = 19 to read 5 which is the first memory location of the number 5. Here 2 is the index number and 8 is the number of bytes or memory slots used by each number.

### 2. Dynamic

## Time Complexity of different data structures in python:
https://wiki.python.org/moin/TimeComplexity

## Python Lists
https://developers.google.com/edu/python/lists

Run time of finding the length of a Python list is `O(1)` since the length of a list is calculated immediately once it is created and updates the count whenever a new element is added.

## Difference between Linked Lists and Array:
A single memory location of an array stores the actual value and the index of the array.  
For example, to store 1, 2, 3 in an Array - First memory location stores the value 1 and index value 0, second memory location stores value 2 and index value 1 and third memory location stores value 3 and index value 2.
After locating first element of the Array, the next element will be identified by adding 1 to the current index value.

But in Linked List we store memory reference of the next element in the current memory location.
For example, to store 1, 2, 3 in a Linked List - First memory location stores the value 1 and the memory address(x0122) of the next value 2, second memory location stores value 2 and the memory address(x0123) of the next value 3 and third memory location stores value 3 and null as memory reference since there are no further elements in the Linked List.

**Doubly Linked List** will have memory address of the next and previous element as well.

## Stacks
Stacks can be really useful when we only care about the most recent elements or the order in which you see and save elements actually matters. When we add an element to a stack we called operation as **Push** and when we remove an element from a stack we called the operation as **Pop**

Last In First Out L.I.F.O



