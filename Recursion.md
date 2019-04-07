A recursive function follows this convention:

**Base case**. This branch is mandatory as it provides the way out from the recurring loop. The base case must provide a condition that will eventually becomes true and returns from the function, or the program’s stack will quickly overflow.

**Induction case**. This branch returns a recursive call to itself or an expression consisting of the recursive call. This breaks down the problem into smaller chunks that can be solved over and over by the same function provided the input to the subsequent call gets induced gradually. In the above case, as sum is being called each time, the array provided as the numbers argument is being induced one starting element at a time.