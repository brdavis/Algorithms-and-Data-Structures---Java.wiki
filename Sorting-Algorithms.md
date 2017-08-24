# Sorting Algorithms
### Selection Sort  
**Description**  
Selections sort is an algorithm that puts an unsorted list into either ascending or descending order (for the purposes of the discussion below we will be working with ascending order). The general idea is that the algorithm is given an unsorted array. Then the algorithm takes the first element of the array and compares it to each other element in the array until it reaches the final element, swapping along the way with any element of lesser idea. After the algorithm finds the smallest number in a pass it places it in the left most spot of the array.

**Algorithm Pseudocode**   
```
selection_sort_algorithm(an array of integers){ 
    for ( i = 1 to length of array) {
        minimum index = i
            // iterate through array to find smallest number in the array
            for (j = i+1 to length of array){ 
                if (array[j] < array[minimum index]) {
                    minimum index = j
                 }
             
            // now that you have the smallest value place it in the left most space of the array
            // this is essentially 'swap'
            temporary variable = array[minimum index] // save the smallest value to the temporary variable
            array[minimum index] = array[i]  // at the index of where the smallest value was found place the value that was in array[i](the left most spot)
            array[i] = temporary variable // in the left most spot place the smallest value
        }
    }
}

```
**Example problem**  
Sorry the array : 2 1 3 4

```
current array: 2 1 3 4
selection_sort_algorithm(2 1 3 4){ 
    for ( i = 0 to 3) {
        minimum index = 0
            // iterate through array to find smallest number in the array
            for (j = 1 to 3){ 
                if (1 < 2? -> yes) {
                    minimum index = 1
                 }
             
            // now that you have the smallest value place it in the left most space of the array
            // this is essentially 'swap'
            temporary variable = array[minimum index]
            array[minimum index] = array[i]  
            array[i] = temporary variable
        }
    }
}

current array: 2 1 3 4
selection_sort_algorithm(2 1 3 4){ 
    for ( i = 0 to 3) {
        minimum index = 1
            // iterate through array to find smallest number in the array
            for (j = 2 to 3){ 
                if (3 < 1? -> no) {
                    minimum index = 1
                 }
             
            // now that you have the smallest value place it in the left most space of the array
            // this is essentially 'swap'
            temporary variable = array[minimum index]
            array[minimum index] = array[i]  
            array[i] = temporary variable
        }
    }
}

current array: 2 1 3 4
selection_sort_algorithm(2 1 3 4){ 
    for ( i = 0 to 3) {
        minimum index = 1
            // iterate through array to find smallest number in the array
            for (j = 2 to 3){ 
                if (4 < 1? -> no) {
                    minimum index = 1
                 }
             
            (now we fall out of the loop)
            // now that you have the smallest value place it in the left most space of the array
            // this is essentially 'swap'
            temporary variable = 1
            array[1] = 2
            array[0] = 1
        }
    }
}
current array: 1 2 3 4

This algorithm would then repeat until the outer loop is finished.

```
 
### Bubble Sort
**Description**  
The bubble sort algorithm puts and unsorted array into order through a series of swapping-  the trite way of describing this algorithm has often been that it produces a sorted list by having the smallest elements "bubble up". Similar to the above algorithm, the smaller elements will be continually pushed to the left. In this algorithm the first element and second element will be compared. If the first element is smaller than the second then it stays in place and the active index is passed to the second element so that the second element can then be compared to the third element. If the first element is larger than the second element then the two elements swap positions (now the value that used to be second is first and the one that used to be first is second). The active index is now in the second position (but indicating what used to be the first value). The second and third elements are now compared. This comparison of pairs continues until the end of the array. If a swap has occurred at any time during this pass then another pass is made this time starting at the next index (in our example above we would start with the second instead of the first index). The algorithm stops when there have been no swaps made during a pass, thus indicating a sorted array.

**Pseudocode**  
```
bubble_sort_algorithm(array of integers){ 
    while(true) {
        for (i = 0 to number of elements) {
            swapped = false		
            for (j = 0 to number of elements){
                //compare the adjacent elements  
                if (array[j] > arary[j+1]){
                //swap them 
                swap( list[j], list[j+1] )		 
                swapped = true
             }
        }  
      //if no number was swapped then loop stops and array is in order
       print array     
}
```
**Example Problem**  
Sorry the array : 2 1 3 4  
```
current array- 2 1 3 4
bubble_sort_algorithm(2 1 3 4){ 
    while(true) {
        for (i = 0 to 3) {
            swapped = false		
            for (j = 0 to number of elements){
                //compare the adjacent elements  
                if (2 > 1? -> no){
                //swap them 
                swap(2, 1)		 
                swapped = true
             }
        }  
      //if no number was swapped then loop stops and array is in order
       print array     
}

current array- 1 2 3 4
bubble_sort_algorithm(2 1 3 4){ 
    while(true) {
        for (i = 0 to 3) {
            swapped = false		
            for (j = 0 to number of elements){
                //compare the adjacent elements  
                if (2 > 1? -> no){
                //swap them 
                swap(2, 1)		 
                swapped = true
             }
        }  
      //if no number was swapped then loop stops and array is in order
       print array     
}
```

### Insertion Sort
### Merge Sort

**Brief Description:**  
This algorithm takes an array and continuously divides it in half until each element is in isolation. Then it starts to combine elements in sorted order by doubling until the array is complete again.

**Algorithm paradigm**  
Divide and Conquer  

**Time Complexity**  
O(nlogn)  

**Space Complexity**  
O(n)  

**In place sorting**  
No- Requires extra array for sorting

**Pseudocode**  
```
function merge_sort(list m)
    // Base case. A list of zero or one elements is sorted, by definition.
    if length of m ≤ 1 then
        return m

    // Recursive case. First, divide the list into equal-sized sublists
    // consisting of the first half and second half of the list.
    // This assumes lists start at index 0.
    var left := empty list
    var right := empty list
    for each x with index i in m do
        if i < (length of m)/2 then
            add x to left
        else
            add x to right

    // Recursively sort both sublists.
    left := merge_sort(left)
    right := merge_sort(right)

    // Then merge the now-sorted sublists.
    return merge(left, right)

function merge(left, right)
    var result := empty list

    while left is not empty and right is not empty do
        if first(left) ≤ first(right) then
            append first(left) to result
            left := rest(left)
        else
            append first(right) to result
            right := rest(right)

    // Either left or right may have elements left; consume them.
    // (Only one of the following loops will actually be entered.)
    while left is not empty do
        append first(left) to result
        left := rest(left)
    while right is not empty do
        append first(right) to result
        right := rest(right)
    return result
```
source: <a href = https://en.wikipedia.org/wiki/Merge_sort>https://en.wikipedia.org/wiki/Merge_sort</a>


### Quick Sort
### Heap Sort