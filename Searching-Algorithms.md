# Searching Algorithms
### Sequential Search
### Linear Search
  
**Brief Description:**  
This algorithm does a brute force search of a list and compares every item in the list to the target value. If there is a match the algorithm returns that the value has been found and where the value is in the list, otherwise, it returns that the value does not exist in the list.

**Algorithm paradigm**  
Search

**Time Complexity**  
Best - O(1)  
Worst - O(n)  
Avg - O(n)    

**Space Complexity**  
O(n)  

**Pseudocode**  
```
int[] array
int target

for i = 0 to length of array
  if array[i] == target 
    return found
  else 
    return not found
```  

### Binary Search