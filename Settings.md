
The `settings.txt` file in the same directory as the executables is used for both `tictactoe_train` and `tictactoe_play`.

```
:Train_Settings:
log                 true
snapshotPath        "./snapshots_0.1_decay"
rewardDecay         0.5
increment           1  100
increment           100 1000
increment           1000 10000
increment           10000 100000
increment           100000 5000000

:CPU_X_Settings:
useSnapshotX        true
snapshotPathX       "./snapshots_0.5_decay"
iterationsX         5000000
rewardThresholdX    0.01
isThresholdFixedX   false
rewardDecayX        0.5

:CPU_O_Settings:
useSnapshotO        false
snapshotPathO       "./snapshots_0.5_decay"
iterationsO         5000000
rewardThresholdO    0.01
isThresholdFixedO   false
rewardDecayO        0.5

:Other_Settings:
playerSide          O
autoContinue        true
```

## CPU Settings
Settings either apply to CPU X or O based on which letter is appended to the variable name.

**`useSnapshot`:** True if a .caffemodel snapshot is used for the CPU, false if pre-generated rewards are used.

**`snapshotPath`:** The path to the snapshots if `useSnapshot` is set to true.

**`iterations`:** Loads the snapshot with the input number of iterations.

**`rewardThreshold`:** The difference allowed between the best position to move to when choosing a move. Basically a setting to dumb down and randomize the CPU a bit.

**`isThresholdFixed`:** True if `rewardThreshold` is applied in a fixed or unfixed manor.

`no:  ((moveReward + 1) >= (bestReward + 1) * (1 - rewardThreshold))` must be true<br>
`yes: (moveReward >= bestReward - rewardThreshold)` must be true

**`rewardDecay`:** (Reward Decay) The decay of the reward after each move. Only applies to pre-generated rewards. AKA, is only used when snapshots are off.

## General Settings

**`playerSide`:** (Player Side) The side the player plays on when against a CPU.

**`autoContinue`:** (Auto Continue) If true, CPU matches will automatically restart after a short period of time.