See source code [here](https://github.com/Musiik-fn/622-Final-Project/blob/main/Task%201/Task1.py)

# Introduction
According to Panos Louridas, author of _Algorithms_, algorithms are about doing something in a specific way, following some kind of steps or sequence. These steps may include a selection that determines which steps to follow, and can be put into a loop or iteration, where they are executed repeatedly to achieve a certain result (Louridas). To be considered a good algorithm, programmers must consider the time complexity, CPU utilization, scalability, and efficiency of the algorithm’s design. Additionally, an algorithm must significantly reduce the operational costs associated with its design and implementation. Time complexity and algorithms are deemed important due to their problem-solving capabilities, automation, optimization, and innovation. This report will detail the development of Python programs that implement recursive and non-recursive versions of linear and binary search algorithms that will allow for user input for a list and the item the algorithm will be searching for. Furthermore, the performances of these two different approaches to the algorithm’s design will be compared against one another across multiple dimensions to gain an understanding of which is the superior option.

# Methodology
## Handling User Input
The user is first asked for two pieces of information by the script: a target integer and a list of integers to search for the target. This interaction is managed by the function `getUserInputs()`. By providing an exit option during input collection, the method makes the user experience more seamless by terminating if the user enters an empty string at any time. A list comprehension is used to split the integers that the user enters and turn them into a list. It also handles removing any extra spaces. Running search algorithms requires this user input, and the function makes sure all inputs are valid integers by managing exceptions and clearly indicating invalid inputs with error messages.

---
### Function: `getUserInputs()`

This function handles user interactions to gather two types of inputs: a target integer and a list of integers from the user, where the list is used to search for the target integer.

### Returns
- **tuple**: Returns a tuple `(userList, userInt)` where `userList` is a list of integers provided by the user and `userInt` is the target integer. Returns `None` if the user exits the function by entering an empty string.

### Behavior
- The function first prompts the user to enter an integer they would like to search for. If the user enters an empty string at this prompt, the function exits and returns `None`.
- If the entered string is not a valid integer, the function prints an error message and prompts the user to enter the integer again.
- After obtaining a valid integer, the function then asks the user to enter a list of integers, separated by commas. This prompt includes a reminder of the target integer.
- If the user enters an empty string at this list prompt, the function prints a message indicating no input was received and exits, returning `None`.
- The function checks that each element in the provided comma-separated list can be converted to an integer. If an element cannot be converted, an error message is displayed, and the user is prompted to re-enter the entire list.

### Source Code
```python
def getUserInputs():
    """A function which will handle getting the inputs from the user: a list of integers. 
    
    Returns:
    - userList, userInt
    
    Entering an empty string will exit the function.
    """
    while True:
        userIntergerInput = input('Enter the integer you would like to search for: ')
        if userIntergerInput == "":
            return None
        try: 
            userInt = int(userIntergerInput)
            break
        except ValueError as er:
            print(f'Error: Could not convert the target into an integer, please try again. Error: {er}')
    
    while True:
        input_string = input(f"Enter elements separated by commas. Your target is {userInt}: ")

        # exit user input function
        if input_string.strip() == "":
            print("No input received. Exiting function.")
            return None  
        
        # handle string to list conversion. checks that each element is an int
        input_list = input_string.split(',')
        try:
            userList = [int(element.strip()) for element in input_list]
            return userList, userInt
        except ValueError as e:
            print(f"Error: Could not convert a value into an integer, please try again. Error: {e}")
```

### Errors and Exceptions
- **ValueError**: If conversion of the target integer or any integer in the list fails, it catches a `ValueError`, prints a relevant error message with details, and asks for the input again.

### Notes
- This function is designed to be used in interactive environments where user input can be provided via standard input (like a console or terminal).
- The function uses a loop to ensure that user input is valid before proceeding to process or return the data.
---

## Using Search Algorithms in Practice
Binary and linear search techniques are implemented both recursively and iteratively in the code:

- **Linear Search (Iterative and Recursive)**: Until the target is located or the list is exhausted, the iterative version (`linearSearchIterative()`) sequentially goes through each element of the list. The recursive variant, `linearSearchRecursive()`, calls itself with a decreased list size (excluding the first entry) until the target is located or the list is exhausted.

- **Binary Search (Iterative and Recursive)**: In the iterative variant (`binarySearchIterative()`), the boundaries are adjusted depending on comparisons with the center element, therefore repeatedly halving the search space. The `binarySearchRecursive()` recursive version does the same thing by calling itself with different boundaries depending on whether the target is more or less than the middle element. The list must be sorted for both binary search methods to work, and this is checked using the formula `sorted(userList) == userList`.

# Performance Results 
To evaluate the performance of each algorithm, metrics such as execution time and memory usages are taken into consideration.
(source code for performance testing [here](https://github.com/Musiik-fn/622-Final-Project/blob/main/Task%201/Task1Performance.ipynb))


**(Figure 1)**

![Figure 1](https://github.com/Musiik-fn/622-Final-Project/blob/main/Task%201/fig1.png)

In the graph above it is shown that the linear iterative search function performs significantly worse than the other algorithms when it comes to execution time.

**(Figure 2)**

![Figure 2](https://github.com/Musiik-fn/622-Final-Project/blob/main/Task%201/fig2.png)

**Execution Times**  
When considering each algorithm on a case-by-case basis with distinct parameters, it can be observed that there is the most amount variation of execution time when there are only ten cases, seen in Configuration 1, with some variation in the linear iterative method spiking at the first test case with 3 seconds, then increasing in execution speed as the program continues. Linear recursive methods initially reduce from six seconds to under one second within the first two cases, however, continue to increase and decrease at an exponential rate as the program continues. Both binary iterative and binary recursive maintain lower execution times as the algorithm continues, with execution times of under one second each. As the number of cases and size increases, binary iterative and binary recursive continue to significantly outperform the linear versions of the algorithms, remaining well below the 50 microsecond threshold (Configuration 4).

**Linear vs Binary Iterations**  

![Figure 3](https://github.com/Musiik-fn/622-Final-Project/blob/main/Task%201/fig3.png)

Comparison between the linear and binary search algorithms can be seen in the graph above. From this graph it can be determined that for each test case for both linear and binary searches, the binary iterative search method is more efficient as it requires fewer iterations compared to the linear iterative search algorithm.

**Function Calls**  
When calling the function, the Linear Search Recursive function calls 128 times (Figure 3) while the Linear Search Iterative method can function calls only four times (Figure 4). Additionally, Binary Search Iterative and Binary Search Recursive have a function call count of eleven and five times respectively, determining that Linear Search Iterative and Binary Iterative Search have higher efficiency in terms of function calls (Figures 5 and 6).

**Memory Usage**  
As far as memory usage is concerned, Binary Search Iterative methods peak at 208.89 mebibytes of storage space with increased increments of 2.72 mebibytes from the starting point to the peak memory usage (Figure 7). Comparatively, Linear Search Iterative peak memory output is

 205.58 mebibytes with increments of 0.09 mebibytes (Figure 8). Additionally, peak memory values and increments for Linear Search Recursive are as follows: 206.16 mebibytes and 0.58 mebibytes (Figure 9). For Binary Search Recursive, memory usage peaks at 206.03 mebibytes with increments of 0.47 mebibytes (Figure 10). From these results, it can be determined that Linear Search Iterative methods have the lowest memory usage and smallest increments.

# Discussion
## Algorithm Efficiency and Use Cases
**Linear Search:**  
**Pros:** Easy to use and efficient with tiny or unsorted datasets.  
**Cons:** Low efficiency with an $O(n)$ average time complexity on big datasets.  
**Use Cases:** Best utilized in situations when there is little to no data sorting and infrequent searches.

**Binary Search:**  
**Pros:** Time complexity of $O(\log{n})$ on sorted lists is highly efficient.  
**Cons:** Needs sorted input; maintaining a sorted dataset requires more time or resources.  
**Use Cases:** Optimal for large, sorted datasets that are retrieved quickly enough to justify the overhead of maintaining the list sorted.

**Practical Considerations**  
Practically speaking, an application's performance can be greatly impacted by the search algorithm selection. For example, situations where the data is not frequently searched and has an unpredictable order may be better suited for linear search. On the other hand, in systems where retrieving data is a routine task, binary search provides significant speed gains that support the necessity of preserving a sorted order.

# Conclusion
Based on the analysis above, it can be determined that overall Binary Iterative Search algorithms outperform the other approaches when comparing execution times, function calling abilities, and iterations completed. However, it is important to note that considering only memory usage, linear iterative search algorithms are the most efficient.

---