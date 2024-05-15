Here's your text formatted with Markdown:

---

### Introduction
According to Panos Louridas, author of _Algorithms_, algorithms are about doing something in a specific way, following some kind of steps or sequence. These steps may include a selection that determines which steps to follow, and can be put into a loop or iteration, where they are executed repeatedly to achieve a certain result (Louridas). To be considered a good algorithm, programmers must consider the time complexity, CPU utilization, scalability, and efficiency of the algorithm’s design. Additionally, an algorithm must significantly reduce the operational costs associated with its design and implementation. Time complexity and algorithms are deemed important due to their problem-solving capabilities, automation, optimization, and innovation. This report will detail the development of Python programs that implement recursive and non-recursive versions of linear and binary search algorithms that will allow for user input for a list and the item the algorithm will be searching for. Furthermore, the performances of these two different approaches to the algorithm’s design will be compared against one another across multiple dimensions to gain an understanding of which is the superior option.

### Methodology
#### Handling User Input
The user is first asked for two pieces of information by the script: a target integer and a list of integers to search for the target. This interaction is managed by the function `getUserInputs()`. By providing an exit option during input collection, the method makes the user experience more seamless by terminating if the user enters an empty string at any time. A list comprehension is used to split the integers that the user enters and turn them into a list. It also handles removing any extra spaces. Running search algorithms requires this user input, and the function makes sure all inputs are valid integers by managing exceptions and clearly indicating invalid inputs with error messages.

#### Using Search Algorithms in Practice
Binary and linear search techniques are implemented both recursively and iteratively in the code:

- **Linear Search (Iterative and Recursive)**: Until the target is located or the list is exhausted, the iterative version (`linearSearchIterative()`) sequentially goes through each element of the list. The recursive variant, `linearSearchRecursive()`, calls itself with a decreased list size (excluding the first entry) until the target is located or the list is exhausted.

- **Binary Search (Iterative and Recursive)**: In the iterative variant (`binarySearchIterative()`), the boundaries are adjusted depending on comparisons with the center element, therefore repeatedly halving the search space. The `binarySearchRecursive()` recursive version does the same thing by calling itself with different boundaries depending on whether the target is more or less than the middle element. The list must be sorted for both binary search methods to work, and this is checked using the formula `sorted(userList) == userList`.

#### Performance Results
To evaluate the performance of each algorithm, metrics such as execution time and memory usages are taken into consideration.

**(Figure 1)**  
In the graph above it is shown that the linear iterative search function performs significantly worse than the other algorithms when it comes to execution time.

**(Figure 2)**  
**Execution Times**  
When considering each algorithm on a case-by-case basis with distinct parameters, it can be observed that there is the most amount variation of execution time when there are only ten cases, seen in Configuration 1, with some variation in the linear iterative method spiking at the first test case with 3 seconds, then increasing in execution speed as the program continues. Linear recursive methods initially reduce from six seconds to under one second within the first two cases, however, continue to increase and decrease at an exponential rate as the program continues. Both binary iterative and binary recursive maintain lower execution times as the algorithm continues, with execution times of under one second each. As the number of cases and size increases, binary iterative and binary recursive continue to significantly outperform the linear versions of the algorithms, remaining well below the 50 microsecond threshold (Configuration 4).

**Linear vs Binary Iterations**  
Comparison between the linear and binary search algorithms can be seen in the graph above. From this graph it can be determined that for each test case for both linear and binary searches, the binary iterative search method is more efficient as it requires fewer iterations compared to the linear iterative search algorithm.

**Function Calls**  
When calling the function, the Linear Search Recursive function calls 128 times (Figure 3) while the Linear Search Iterative method can function calls only four times (Figure 4). Additionally, Binary Search Iterative and Binary Search Recursive have a function call count of eleven and five times respectively, determining that Linear Search Iterative and Binary Iterative Search have higher efficiency in terms of function calls (Figures 5 and 6).

**Memory Usage**  
As far as memory usage is concerned, Binary Search Iterative methods peak at 208.89 mebibytes of storage space with increased increments of 2.72 mebibytes from the starting point to the peak memory usage (Figure 7). Comparatively, Linear Search Iterative peak memory output is