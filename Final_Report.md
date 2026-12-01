# CPSC 335 Final Project Report

Export this file as a PDF named `Report_<Theme>_<LastName1>_<LastName2>.pdf` and submit it on Canvas.

## 1. Team and project
- Project option: ShipSmart
- John Lucas: Parts 2, 4, 6, and 8
- Jimmy To: Parts 1, 3, 5, 7
- Why we chose this project (2-3 sentences): 
We chose ShipSmart because it was the most practical and relatable project option, espeically with the holiday season approaching. Delivery companies face challenges such as prioritizing orders, maximizing vehicle capacity, and finding efficient delivery routes. This project allowed us to apply the algorithms we learned throughout the semester to real-world logistical problems.

## 2. Links
- Live app (Streamlit Community Cloud): https://cpsc335-shipsmart-xgda3z6pg8yvjpxhjp48cm.streamlit.app/
- GitHub repository: https://github.com/elm7ninja/CPSC335-ShipSmart

## 3. Self-check result

All eight algorithm parts passed the provided self-check.
The rules check also confirmed that no prohibited built-in
shortcuts were used.

![Self-check results](Final%20project%20335.png)

## 4. Big-O table
| Part | Function | Time complexity | One sentence: why |
|---|---|---|---|
| 1 | build_index | O(n) expected | Visits each record once using dictionary operations. |
| 2 | merge_sort | O(n log n) | Recursively divides the list and merges the sorted halves. |
| 2 | lower_bound | O(log n) | Reduces the search range by half each iteration. |
| 3 | MinHeap.push / pop | O(log n) amortized | Moves an item up or down the height of the heap. |
| 4 | greedy_select | O(n log n) | Sorts items by value-to-weight ratio before selecting them. |
| 5 | dp_select | O(n x C) | Evaluates each item for every possible capacity. |
| 6 | bfs_reachable | O(V + E) | Visits each reachable vertex and examines its edges. |
| 6 | dijkstra | O((V + E)log V) | Uses a min-heap to process shortest-path distances in a simple graph. |
| 6 | mst_kruskal | O(V + E log E) | Sorts edges and uses union-find to prevent cycles. |
| 7 | kmp_search | O(n + m) | Builds a prefix table and scans the text without backtracking. |
| 8 | tour_brute_force | O(n x n!) | Evaluates every permutation and calculates the total cost of each route. |
| 8 | tour_heuristic | O(n^2 + k x n^3) | Uses nearest neighbor followed by k passes of 2-opt improvement. |

## 5. Doubling test (Speed report tab)

### Function 1: merge_sort

| Input size (n) | Time (seconds) | Doubling ratio |
|---:|---:|---:|
| 2000 | 0.0033 | N/A |
| 4000 | 0.0070 | 2.14 |
| 8000 | 0.0148 | 2.11 |
| 16000 | 0.0317 | 2.14 |
| 32000 | 0.0663 | 2.09 |

The average doubling ratio was approximately 2.12.
This is consistent with the expected O(n log n) time
complexity because the execution time increases
slightly more than twice when the input size doubles.
Minor differences in the ratios may be caused by
background processes and measurement overhead.

### Function 2: dp_select

| Capacity (C) | Time (seconds) | Doubling ratio |
|---:|---:|---:|
| 250 | 0.0009 | N/A |
| 500 | 0.0020 | 2.17 |
| 1000 | 0.0040 | 2.03 |
| 2000 | 0.0081 | 2.01 |
| 4000 | 0.0176 | 2.18 |

The average doubling ratio was approximately 2.10.
This matches the expected O(n x C) time complexity
because the number of items remains constant while
the capacity doubles. The execution time approximately
doubles as the capacity increases. Minor differences
in the ratios may be caused by background processes
and measurement overhead.

## 6. Greedy vs dynamic programming
When testing ShipSmart, we set the van weight limit to 48 kg and considered 15 candidate orders. The greedy algorithm achieved a total delivery value of 238, while dynamic programming achieved 273, which was an improvement of 35. Greedy performed worse because it selected items based on their value-to-weight ratios without considering how different combinations of items could produce a better result. Dynamic programming considered alternative combinations within the weight limit, allowing it to find the optimal solution. This demonstrates that greedy can be efficient but does not always produce the best possible outcome.

## 7. The NP-hard part

### Brute-force execution time

| Number of stops | Execution time (seconds) |
|---:|---:|
| 9 | 0.6039 |
| 10 | 5.4771 |

On my computer, the brute-force algorithm completed up to
9 stops in under 5 seconds using a synthetic distance table.
With 10 stops, the execution time increased to 5.4771 seconds,
exceeding the five-second limit.

### Heuristic compared to the exact solution

When testing seven delivery stops in ShipSmart, the brute-force
algorithm found an optimal route of 94 minutes. The nearest-neighbor
and 2-opt heuristic also produced a route of 94 minutes, resulting
in a difference of zero minutes and an optimality gap of 0%.
Although the heuristic does not guarantee an optimal solution,
it matched the exact solution in this example.

### Why brute force is impractical for 50 stops

Brute force is impractical for 50 stops because the number of
possible routes grows factorially as more stops are added.
With 50 stops, the algorithm would need to evaluate approximately
3.04 x 10^64 possible orderings, requiring an unrealistic amount
of computation time. A heuristic provides a practical alternative
by finding an efficient route without evaluating every ordering.

## 8. Limitations
1. ShipSmart uses simulated delivery data instead of real-time information. The application does not account for traffic, weather conditions, accidents, or unexpected delivery delays, which could affect the accuracy of the estimated travel times.

2. The brute-force route optimization algorithm has limited scalability because its execution time grows factorially as the number of stops increases. Although the heuristic is more practical for larger datasets, it does not guarantee the optimal solution.

## 9. Contributions
John Lucas:
I implemented Parts 2, 4, 6, and 8, which included merge sort, binary search, greedy selection, graph algorithms, and the Traveling Salesman Problem. I also managed our GitHub repository, resolved merge conflicts, and assisted with integrating our algorithms. I tested the application using the provided self-check, unit tests, and Streamlit interface to verify the functionality and performance of our implementations.

Jimmy To:
I worked on Parts 1, 3, 5, and 7, which included hash table lookup, the MinHeap priority queue, dynamic programming, and KMP string searching. I also assisted with debugging, testing the algorithms, and collaborating through GitHub to integrate our implementations. Additionally, I contributed to organizing and preparing the final project report.
