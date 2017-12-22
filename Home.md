Welcome to the chess-alpha-zero wiki!

# What I'm doing on this fork:

### Model:
* Input: 12 planes for pieces, 4 planes for castling, 1 plane for 50 move rule and 1 plane for en-passant (no history, flip-color transform). Simple and reduces overfitting (in theory)
* Hidden: conv3-256 + 7 residual, batchnorms in between (total 15 conv layers)
* Output: 1968-wide vector for policy, scalar for value

### Speed improvements:
* All workers are multithreaded/multiprocess
* SL and opt are especially fast, loading thousands of games in minutes which is great for collecting more data!
* self-play/eval/uci are also several times faster.

### SL techniques:
* Weight policy by ELO
* Training on the material value of position

### Other:
* Extraneous bias removal

# TODO:
* Implement MCTS in C++
* Variable regularization....
* Try 5x5 convs in the first few layers

# Proposed model growth timeline:
* Transfer initialize, padding only the first conv layer to 5x5 and leaving all residuals.
* If it goes well I can convert the first residual block, then the second, etc. until it's too slow or it stops helping.
* Then I just add more 3x3 residuals at the back before the output heads, initialized to 0 (the identity for res blocks).

# Goals:
* Get a model that beats the materialistic MCTS agent