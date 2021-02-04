Circuits are described by series of functions. Each function has access to the full stack above it. Functions at a given depth are run sequentially, using post-order tree traversal. 

1. Declare any values to be used within the function. 
    - Declared values exist only within the local scope, and are removed from the declared_values stack once you exit the scope.
    - Values declared at a given depth are accessible from any greater depth.
 2. Once all values you need have been declared, you can call a function. 
    - The number of values from the declared_values stack used depends upon the function itself. 
    - If the declared_values stack doesn't hold enough values, the program will usually crash (unless you are outputting an unicode character, in which case it will fill the deficit with 0's).
 3. The output from the function will be the only value retained from that function once it exits the
local scope.