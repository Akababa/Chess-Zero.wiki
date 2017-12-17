So there is the problem of every game drawing by repetition... 

### Possible causes
* Same model on both sides (duh)
* I flipped all the data so white and black data points are isomorphic
* Not enough exploration or noise?
* Not enough training data
* Bug in MCTS??

### Possible solutions
* Train white and black separately with a color plane
* Augment training data with SL
* Adjudicate the drawn matches