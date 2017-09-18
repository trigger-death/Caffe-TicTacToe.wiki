# **Settings**
Settings for `tictactoe_play` can be modified within `settings.txt` or in-game while settings for `tictactoe_train` can only be modified in `settings.txt`.

### [Here is the settings.txt used in the project](https://github.com/trigger-death/Caffe-TicTacToe/blob/master/settings.txt)

![Settings Window](https://i.imgur.com/gDy5BlJ.png)

## Settings File
The `settings.txt` file in the same directory as the executables is used for both `tictactoe_train` and `tictactoe_play`.

The settings file is used for setting defaults when playing Tic-Tac-Toe, or setting up learning when training Tic-Tac-Toe. Any non-blank line will be ignored if there are no whitespaces and the name does not match that of a variable.

## Train Settings

**`bool log`:** True if testing is output to the console.

**`string snapshotPath`:** The path to where snapshots are loaded from.

**`float rewardDecay`:** The decay of the reward after each move. This will be permanent for the trained snapshots so it's best to label the snapshot path with the decay number. Must be between 1 and 0.

**`int,int increments`:** Defines a range for how often to make a snapshot. The first number listed is the number of iterations to make before testing and creating a snapshot. The second number is the number of total iterations to stop at. If there are more increments defined after the finished one, then instead of stopping, the increments will move onto the next listing.

## CPU Settings
Settings either apply to CPU X or O based on which letter is appended to the variable name. When in the Change Settings menu, changing the CPU can be done at the top option with the left and right arrow keys.

**`bool useSnapshot`:** (Use Snapshot) True if a .caffemodel snapshot is used for the CPU, false if pre-generated rewards are used.

**`string snapshotPath`:** (Snapshot Path) The path to the snapshots if `useSnapshot` is set to true.

**`iterations`:** (Iterations) Loads the snapshot with the input number of iterations.

**`float rewardThreshold`:** (Reward Threshold) The difference allowed between the best position to move to when choosing a move. Basically a setting to dumb down and randomize the CPU a bit. Must be between 1 and 0.

**`bool isThresholdFixed`:** (Fixed Threshold) True if `rewardThreshold` is applied in a fixed or unfixed manor.

`no:  ((moveReward + 1) >= (bestReward + 1) * (1 - rewardThreshold))` must be true<br>
`yes: (moveReward >= bestReward - rewardThreshold)` must be true

**`float rewardDecay`:** (Reward Decay) The decay of the reward after each move. Only applies to pre-generated rewards. AKA, is only used when snapshots are off. Must be between 1 and 0.

## General Settings

**`side playerSide`:** (Player Side) The side the player plays on when against a CPU. Specify `X` or `O`.

**`bool autoContinue`:** (Auto Continue) If true, CPU matches will automatically restart after a short period of time.