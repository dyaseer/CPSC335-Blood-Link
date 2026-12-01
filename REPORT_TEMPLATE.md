# CPSC 335 Final Project Report

Export this file as a PDF named `Report_<Theme>_<LastName1>_<LastName2>.pdf` and submit it on Canvas.

## 1. Team and project
- Project option: GridRestore / ShipSmart / BloodLink
- Student A (Parts 1, 2, 3, 7, 8): Dawood Yaseer
- Student B (Parts 4, 5, 6): Miko Siquian
- Why we chose this project (2-3 sentences): BloodLink was a project that caught our attention with the idea around a software that benefits society from a medical standpoint. In a sense, this project was similar to Rescue Route; however, it was more closely associated with hospitals in need of blood, for patients, rather than food for shelters and any communities in need of donations.

## 2. Links
- Live app (Streamlit Community Cloud): https://cpsc335-blood-link.streamlit.app/
- GitHub repository: https://github.com/dyaseer/CPSC335-Blood-Link

## 3. Self-check result
Paste a screenshot of `python check_project.py` (the summary lines).![alt text](selfcheck.png)

## 4. Big-O table
| Part | Function | Time complexity | One sentence: why |
|---|---|---|---|
| 1 | build_index | O(n) | Scans through the list and builds a hashmap based off of the list (from a single scan)|
| 2 | merge_sort | O(n log n) | Iterates through a subsecton of the list that halves at each layer, splitting, sorting, then merging |
| 2 | lower_bound | O(log n) | Searches through the list whilst cutting the available pool in half at every step |
| 3 | MinHeap.push / pop | O(log n)| Pushes a value to the end of a list and 'bubbles' it upward depending on if the parent node is a lesser value, switches the end value to the start then pops, similarly bubbling the top value down until it is in the correct position |
| 4 | greedy_select | O(n log n) | Uses merge sort to sort by the specified value |
| 5 | dp_select | O(n * capacity) | Fills a table of n * capacity values, each table fill works in O(1) |
| 6 | bfs_reachable | O(V + E) | BFS travels to each vertex and looks along each edge once |
| 6 | dijkstra | O((V + E) log V)| Processes each edge an vertex whilst working with a priority queue (min heap) |
| 6 | mst_kruskal | O(E log E)| Sorts through every edge using merge sort |
| 7 | kmp_search | O(n + m) | Scans the pattern once in O(n), then goes over the entire text in O(n), never backtracking |
| 8 | tour_brute_force | O(n!) | Uses a permutation based system, where each possible node has n * (n-1) * (n-2) * ... * 1 options to individually test and compare |
| 8 | tour_heuristic | O(n^2) | Uses nearest neighbor, which works in O(n^2), by comparing each node against another, to choose the closest one, then refines the path with 2-opt, another O(n^2) algorithm which compares each edge to another edge to check whether there is a better fit than the current path |

## 5. Doubling test (Speed report tab)
Run the doubling test for TWO functions. For each, paste the table (or a screenshot) and answer:
- What ratio do you see when n doubles?
- Does it match your Big-O? If not, why might that be?

![alt text](kmpsearch.png)
KMP Search - Roughly a ratio of 1.7-1.9, which makes sense due to the nature of the time complexity of O(n + m). The algorithm searches the entire string once, so if the value of n doubles, the time to process the information using the algorithm should also double.

![alt text](mergesort.png)
Merge Sort - Roughly a ratio of around 2.1, which makes sense given the time complexity of O(n log n). The algorithm should increase by around double (and a bit more) the previous' time if the n value doubles. The reason for this doubling is due to the merge sort algorithm having to sort twice as many values and scan between them; however, if the time for accessing a specific value (binary search) was included here, the ratio between the algorithm searching for one value in n values vs. 2n values would be much less noticeable.

## 6. Greedy vs dynamic programming
Using your app, describe one setting where greedy loses to DP. Give the numbers from both, and explain in your own words why greedy's choice was worse.

The Dynamic Programming algorithm beats Greedy given the following numbers: 33 cooler spaces, 26 candidates (sorted). This results in Dynamic Programming helping 150 patients, beating Greedy Algorithm by 4 additional patients, whereas Greedy Algorithm was only able to assist 146 patients. The reason that Dynamic Programming beats Greedy algorithm in this specific situation (and will always be as good as greedy, if not better), due to it essentially keeping a cache of every option that is available. Dynamic Programming does take longer to compute, but is much more thorough in its checking of values to ensure that the program determines the best possible choice in the situation, rather than relying on a "good enough" metric that Greedy usually works with (unless a problem is specifically designed to work with Greedy).

## 7. The NP-hard part
- Up to how many stops does brute force finish in under 5 seconds on your laptop?
- In one example, how far was the heuristic from the exact answer?
- In 2-3 sentences: why can't we use brute force for 50 stops?

For the NP-Hard task, of calculating a route, as like TSP (Traveling Sales Person), the maximum number of stops that the brute force method could handle was 9 stops. In one specific example, of 9 stops, the heuristic predicted a 96 minute route when the exact most optimal route was 94 minutes; this was a 2 minute gap in between the heuristic and the most optimal answer. Using brute force runs the algorithm in an O(n!) time complexity, for a smaller number of nodes, this number is not necessarily one that raises caution; however, if a user were to try using this exact algorithm to find the most optimal path, it would scale heavily to a point where it is strictly not possible with our level of computing. For this specific example, O(50!) would result in there being roughly 3.0414093e+64 different operations to run, which is not a viable solution.

## 8. Limitations
Two limitations of your app or of the simulated data.

In the current app interface, there is no option to specifically input data on the website, any current data input relies strictly to work with the current system of using (x, y) coordinates for location with modifying the units.json file directly. This feature can be implemented fairly easily, but as of this current moment, it does not exist, and cannot be used directly as a software for real life hospitals.

The current implementation of many algorithms is not using the optimized libraries but instead, hand-coded algorithms that run slower just due to outside factors (such as a slower language, python vs. C), the reliability of hardware/modifying data that quickly on a single .json file over a proper database, and more issues that would become far more prevalent as more users start using the program.

## 9. Contributions
Each student writes 2-3 sentences on what they built and tested.

Dawood Yaseer:
For this project, I completed several of the algorithms such as: building the index, merge sort, binary search, a priority queue (min-heap with all operations such as peek, push, pop), KMP search, the brute force search of finding the most optimal path, as well as the heuristic search of finding the most optimal path. I created the repository for the project, deployed the app via streamlit, and also completed the report document. As a partner, I took on the role of Student A, completing parts (1, 2, 3, 7), and additionally completed part 8.

Miko Siquian:
For this project, I completed several algorithms such as: the greedy algorithm, the dynamic programming algorithm, breadth-first search, an algorithm to find the shortest path (dijkstra), and an algorithm to find the minimum spanning tree. Additionally, I completed the prerequisite assignment, for selecting and launching the application live. I took on the role of Student B, completing parts (4, 5, 6)
