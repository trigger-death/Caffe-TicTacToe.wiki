# **Rewards**

Rewards are generated based on the chance of winning from the possible moves that can be made in the future.

A move with a reward of `1` means X has a 100% chance of winning and a reward of `-1` means O has a 100% chance of winning. A move with a reward is `0` means there is a 100% chance of causing a tie.

The reward of any move that does not end the game will be an average of all of the rewards of the moves that can be made in the future after said move is made. A reward decay is also applied. Reward decay is used in order to give higher priority to moves that cause a faster win.