String Permutation II
Re-coding 
Two bug in the code
1. didn't new a string to put in the array.
2. nums[i] == nums[i - 1]  &&  visited[i-1] == 0 means current element can't be used since the previous hasn't been used. 

String Permutation I 
if there are two loops, break only break one at a time. 