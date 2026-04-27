# Dijkstra's Algorithm
Dijkstra’s algorithm fails because it cannot look ahead to see that a more expensive initial step might lead to a cheaper total cost due to the negative weight.
For example: A 3 vertice directed graph (A,B,C) with edge (A-->B)=3, edge(A-->C)=10, and edge(C-->B)=(-8). Dijkstra’s algorithm starts at vertice A and moves to B due to 
3 weighing less than 10 and concludes that the shortest route to B is 3 even though reaching B through C is only 2. This remains the same even after the (-8) weighted edge is reached 
since Dijkstra’s algorithm can't update distances for vertices it already visited.

<img width="400" height="225" alt="Screenshot_20260426_233520_Samsung Notes" src="https://github.com/user-attachments/assets/9945aa4a-893a-4686-945a-1bb2f9d87cd9" />

