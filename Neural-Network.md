If we want to represent all squares the same way, there are 4096 possible states:
2 to the power of 12 (0, 1, 2, 3 or 4 black stones, 0, 1, 2, 3 or 4 white stones, locked by black or locked by white).

Since there are 25 squares, a complete state of the game can be represented by a 25x4096 matrix.

Moreover, we can provide as input of the Neural Network the N last game states, making its input a 25x4096xN tensor.