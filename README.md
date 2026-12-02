# Pract1-DAA-
 SUMMARY OF PRACTICAL 1:
                 In 1st practical we learn about sorting algorithms they are:
                 1. Bubble sort
                 2. Selection sort
                 3. Insertion sort
                 4. Merge sort
                 5. Quick sort
Sorting is the process of arranging data in a specific order, usually ascending (smallest to largest) or descending (largest to smallest).\
        Real-life example:
                        Imagine you arrange your books by their height—from the shortest to the tallest. That is sorting.

CONCLUSION: LEARNING OF SORTING ALGORITHMS

                   ** PRACTICAL2**
SUMMARY OF PRACTICAL 2: In practical 2 we learn about liner and Binary search algorithms
Linear Search: Linear Search checks each item one by one until it finds the required item or reaches the end of the list.
Binary Search: Binary Search finds an item by checking the middle element first and then searching only the left or right half. It works only on a sorted list.

CONCLUSION: Use Linear Search for small or unsorted lists, and Binary Search for large, sorted lists to get faster results.


                   PRACTICAL3**
SUMMARY OF PRACTICAL 3: In practical3 we learn about heap sort 
In that we learn about MAX and MIN heap sort also
HEAP SORT:Heap sort is a sorting algorithm that uses a heap data structure to arrange elements in ascending or descending order.
MAX HEAP:A Max Heap is a complete binary tree where the parent node is greater than or equal to its children.
MIN HEAP:A Min Heap is a complete binary tree where the parent node is smaller than or equal to its children.
Ascending order (small → large) → use a Max Heap.
Descending order (large → small) → use a Min Heap.
CONCLUSION:Heap sorting is a simple and efficient sorting method that uses a **heap data structure**. It arranges the elements in the required order by repeatedly selecting the largest or smallest element. **Max Heap is used for ascending order**, and **Min Heap is used for descending order**.



          ** **PRACTICAL-4****
           ITERATIVE & RECURSIVE FACTORIAL
The iterative factorial program uses a loop to multiply numbers from 1 to n
 It is simple, efficient, and does not require additional function calls. Its time complexity is O(n) and space complexity is O(1).
 The recursive factorial program calculates the factorial by calling itself until it reaches the base case (0 or 1). It is easy to understand but uses extra memory due to recursive function calls. Its time complexity is O(n) and space complexity is O(n).

CONCLUSION: Both iterative and recursive methods correctly calculate the factorial of a number. The iterative approach is more memory-efficient and faster for larger values, while the recursive approach is simpler and demonstrates the concept of recursion clearly. The choice of method depends on the program's requirements and readability.



 **    PRACTICAL-07**
       # Coin Change Problem using Dynamic Programming
SUMMARY:
The Coin Change (Making Change) problem was implemented using the Dynamic Programming technique in Python. The program accepts coin denominations and the target amount as user input. A dynamic programming array is used to store the minimum number of coins required to form each amount. By considering all possible coin denominations, the program efficiently determines the minimum number of coins needed.
CONCLUSION:
The experiment successfully demonstrates the use of Dynamic Programming to solve the Coin Change problem.
The program correctly finds the minimum number of coins required for the given amount and demonstrates how dynamic programming can be applied to optimization problems.


  
  ** **PRACTICAL-05** **
   # KNAPSACK USING DYNAMIC ALGORITHM
  
Summary
The 0/1 Knapsack problem is solved using Dynamic Programming by creating a table to store the maximum value for different capacities. For each item, we decide whether to include or exclude it.
Conclusion
Dynamic Programming provides an efficient way to solve the Knapsack problem by avoiding repeated calculations. The algorithm finds the maximum value that can be carried within the given capacity.
**


# PRACTICAL-06**
#Implementation of chain matrix multiplication using dynamic
programming.
SUMMARY:
Matrix Chain Multiplication uses **Dynamic Programming** to find the best order for multiplying matrices. It stores the results of smaller problems to avoid repeated calculations.
CONCLUSION:
The algorithm finds the **minimum number of scalar multiplications** efficiently. Its time complexity is O(n³) and space complexity is O(n²).
**


**PRACTICAL-08**
In this class we learned about BFS-BREADTH FIRST SEARCH & 
                               DFS-DEAPTH FIRST SEARCH
SUMMARY:DFS uses a stack and goes deep into one path before backtracking.
BFS uses a queue and visits nodes level by level.
Both use an adjacency list to store the graph and a visited set to avoid revisiting nodes.
Conclusion
DFS is useful for path finding and exploring deep structures, while BFS is better for finding the shortest path in an unweighted graph. Both are simple and efficient for graph traversal.



**PRACTICAL-09**  PRIMS ALGORITHM
SUMMARY:Prim’s Algorithm is a greedy algorithm used to find the Minimum Spanning Tree (MST) of a connected, weighted, undirected graph. 
It starts from any vertex and repeatedly selects the minimum-weight edge that connects a visited vertex to an unvisited vertex.
This process continues until all vertices are included.
CONCLUSION:Prim’s Algorithm provides an efficient way to connect all vertices
of a graph with the minimum possible total edge weight and without forming cycles.
It is commonly used in network design, road systems, computer networks, and cable connections.



**#PRACTICAL-10**
Kruskal’s algorithm is used to find the Minimum Spanning Tree (MST) of a connected, weighted, undirected graph.
It selects edges with minimum weights without forming cycles.
It helps to connect all vertices with minimum total cost.
Summary
- Sorts all edges in increasing order of weight.
- Selects the minimum-weight edge.
- Avoids cycles using the Union-Find method.
- Continues until V-1 edges are selected.
- Produces a Minimum Spanning Tree with minimum total cost.



 **#PRACTICAL-11**
- Summary
- Floyd-Warshall algorithm finds the shortest paths between all pairs of vertices.
- It uses a distance matrix to store the shortest distances.
- Each vertex is considered as an intermediate vertex.
  **Conclusion**
Floyd-Warshall algorithm is used to find the shortest paths between every pair of vertices in a weighted graph. It efficiently updates distances by considering all possible intermediate vertices.
Time Complexity: \(O(V^3)\)
Space Complexity: \(O(V^2)\)



**#PRACTICAL-12**
Summary
- TSP finds the shortest possible route to visit all cities.
- It starts from a selected city.
- It checks all possible routes.
  Conclusion
The Travelling Salesman Problem finds the minimum-cost route to visit every city exactly once and return to the starting city. The program checks all possible routes and displays the best path.
Time Complexity: \(O(n!)\)
Space Complexity: \(O(n)\)
