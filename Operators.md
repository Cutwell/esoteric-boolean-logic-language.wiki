BooleanFu syntax is inspired by popular esoteric programming languages, such as BrainF*ck. 
Similarly to other esoteric language, the number of operators is limited, forcing users to program with limited resources. 
The purpose of BooleanFu is to encourage creation of lowest level programming, where developers construct circuit simulations, with only a minor layer of abstraction. 

|Symbol: |  Function:  |        Pass(no bits): | Outputs:      |       Exemplar Syntax: |
|:---:|:---:|:---:|:---:|:---:|
|^        |  and             |  2            |  1bit               |  ```([A][B]^)``` |
|¬        |  not             |  1            |  1bit               |  ```([A]¬)``` |
|v        |  or              |  2            |  1bit               |  ```([A][B]v)``` |
|i        |  input           |  1            |  1bit               |  ```(i)``` |
|o        |  output          |  1            |  1bit to shell      |  ```([A]o)``` |
|U        |  unicode output  |  7            |  unicode character  |  ```([A]U)``` |
|x        |  exclusive or    |  2            |  1bit               |  ```([A]x[B])``` |