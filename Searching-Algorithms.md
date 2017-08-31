# Searching Algorithms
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
**Brief Description:**  
This algorithm tries to decrease search time from linear search. The algorithm starts with an ascending sorted array and finds the element at the mid point of the array. If the target is smaller than the mid point then the array is halved and the process is repeated with the left side of the array, if the target is larger than the mid point the the same thing occurs with the right side of the array. Eventually, the target will become the mid point element and be returned.

**Algorithm paradigm**  
Search

**Time Complexity**  
Best - O(1)  
Worst - O(log n)  
Avg - O(log n)    

**Space Complexity**  
O(n)  

**Pseudocode**  
```
int[] array
int target

search (array, lowest index, highest index, target number)
  check that there's still items in array
    if (mid point = target)
       return mid point
    if (target < mid point)
      search(left array)
    if (target > mid point) 
      search(right array)
  return not found
```  
