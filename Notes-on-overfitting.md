## Policy
1. A network that predicts uniform policy every time will incur a mean crossentropy loss of ln(C) where C is the number of categories. Here C=1968 so an "upper bound" of 7.585 loss.

## Value
1. Self play keeps resigning
2. If you assume most "normal" chess games are pretty even until halfway through, you get a lower bound of 0.5 on asymptotic MSE. (I think) this is decreasing in the average elo of the players and also the elo difference between the players. If you assume half of GM games are draws too, the lower bound goes down to 0.25.
3. AZ had 5000 TPUs running self play and only 64 running SGD