Tyring to optimize Deuterium's queen piece values in opening and ending.
QueenValueOp 0.65 is internally multiplied by 1000, so 0.65x1000 is 650. Let's see if it is able to increase it from 650.

There are 4 games played per match before measuring the gradient. Max iteration is set to 10000.

[Queen piece value plot](https://fsmosca.github.io/spsa/)

```
PS D:\github\spsa> python game-optimizer.py QueenValueOp 0.65 QueenValueEn 0.65                                         parameters = QueenValueOp 0.65 QueenValueEn 0.65
read_parameters :  THETA_0 = { QueenValueEn = 0.6500; QueenValueOp = 0.6500; }
theta  = { QueenValueEn = 0.6500; QueenValueOp = 0.6500; }
**args = { QueenValueEn = 0.5500; QueenValueOp = 0.7500; }
goal   = 0.3732928932188134
**args = { QueenValueEn = 0.7500; QueenValueOp = 0.5500; }
goal   = 0.6232928932188134
iter = 1
mean goal (all)   = -0.4982928932188134
mean theta (all)  = { QueenValueEn = 0.6500; QueenValueOp = 0.6500; }
mean goal (best)  = -0.4982928932188134
mean theta (best) = { QueenValueEn = 0.6500; QueenValueOp = 0.6500; }
-----------------------------------------------------------------
theta  = { QueenValueEn = 0.6501; QueenValueOp = 0.6499; }
**args = { QueenValueEn = 0.5765; QueenValueOp = 0.7235; }
goal   = 0.4987451390735584
**args = { QueenValueEn = 0.7237; QueenValueOp = 0.5763; }
goal   = 0.12374148720108825
iter = 2
mean goal (all)   = -0.40476810317806833
mean theta (all)  = { QueenValueEn = 0.6501; QueenValueOp = 0.6499; }
mean goal (best)  = -0.4984436418370617
mean theta (best) = { QueenValueEn = 0.6255; QueenValueOp = 0.6745; }
-----------------------------------------------------------------
theta  = { QueenValueEn = 0.6492; QueenValueOp = 0.6508; }
**args = { QueenValueEn = 0.6229; QueenValueOp = 0.6771; }
goal   = 0.7495377944263313
**args = { QueenValueEn = 0.6755; QueenValueOp = 0.6245; }
goal   = 0.6245644514940955
iter = 3
mean goal (all)   = -0.49886244310545
mean theta (all)  = { QueenValueEn = 0.6498; QueenValueOp = 0.6502; }
mean goal (best)  = -0.5738866342863224
mean theta (best) = { QueenValueEn = 0.6350; QueenValueOp = 0.6650; }
-----------------------------------------------------------------
theta  = { QueenValueEn = 0.6483; QueenValueOp = 0.6517; }
**args = { QueenValueEn = 0.6229; QueenValueOp = 0.5840; }
goal   = 0.499177399848455
**args = { QueenValueEn = 0.6737; QueenValueOp = 0.7195; }
goal   = 0.7491673850000101
iter = 4
mean goal (all)   = -0.5301899304351456
mean theta (all)  = { QueenValueEn = 0.6494; QueenValueOp = 0.6506; }
mean goal (best)  = -0.5882539937542967
mean theta (best) = { QueenValueEn = 0.6388; QueenValueOp = 0.6612; }
-----------------------------------------------------------------
theta  = { QueenValueEn = 0.6493; QueenValueOp = 0.6526; }
**args = { QueenValueEn = 0.6696; QueenValueOp = 0.5924; }
goal   = 0.6243093172164794
**args = { QueenValueEn = 0.6290; QueenValueOp = 0.7129; }
goal   = 0.74924914993412
iter = 5
mean goal (all)   = -0.5615077910631766
mean theta (all)  = { QueenValueEn = 0.6494; QueenValueOp = 0.6510; }
mean goal (best)  = -0.6101484914922974
mean theta (best) = { QueenValueEn = 0.6411; QueenValueOp = 0.6593; }
-----------------------------------------------------------------
theta  = { QueenValueEn = 0.6486; QueenValueOp = 0.6534; }
**args = { QueenValueEn = 0.6241; QueenValueOp = 0.5886; }
goal   = 0.4992299281144223
**args = { QueenValueEn = 0.6731; QueenValueOp = 0.7182; }
goal   = 0.6241833594035215
iter = 6
mean goal (all)   = -0.5615409331791424
mean theta (all)  = { QueenValueEn = 0.6493; QueenValueOp = 0.6514; }
mean goal (best)  = -0.61155197828342
mean theta (best) = { QueenValueEn = 0.6443; QueenValueOp = 0.6652; }
-----------------------------------------------------------------

...

theta  = { QueenValueEn = 0.7897; QueenValueOp = 0.9255; }
**args = { QueenValueEn = 0.7618; QueenValueOp = 0.9365; }
goal   = 0.8714711202573822
**args = { QueenValueEn = 0.8176; QueenValueOp = 0.9145; }
goal   = 0.6212733840147103
iter = 150
mean goal (all)   = -0.6634304963413845
mean theta (all)  = { QueenValueEn = 0.7851; QueenValueOp = 0.8871; }
mean goal (best)  = -0.8054456275014665
mean theta (best) = { QueenValueEn = 0.7541; QueenValueOp = 0.8734; }

...
```
