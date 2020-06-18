Tyring to optimize Deuterium's queen piece values in opening and ending.
QueenValueOp 0.65 is internally multiplied by 1000, so 0.65x1000 is 650. Let's see if it is able to increase it from 650.

There are 4 games played per match before measuring the gradient. Max iteration is set to 100.

[Queen piece value plot](https://fsmosca.github.io/spsa/)

```
D:\github\spsa>python game-optimizer.py --iteration 100 --param "QueenValueOp 650 300 1500 1000, QueenValueEn 650 300 1500 1000"
parameters = QueenValueOp 650 300 1500 1000, QueenValueEn 650 300 1500 1000
theta  = {'QueenValueOp': {'value': 0.65, 'min': 300, 'max': 1500, 'factor': 1000}, 'QueenValueEn': {'value': 0.65, 'min': 300, 'max': 1500, 'factor': 1000}}
**args = {'QueenValueOp': {'value': 0.55, 'min': 300, 'max': 1500, 'factor': 1000}, 'QueenValueEn': {'value': 0.75, 'min': 300, 'max': 1500, 'factor': 1000}}
goal   = 0.5812928932188134
**args = {'QueenValueOp': {'value': 0.75, 'min': 300, 'max': 1500, 'factor': 1000}, 'QueenValueEn': {'value': 0.55, 'min': 300, 'max': 1500, 'factor': 1000}}
goal   = 0.5812928932188134
**args = {'QueenValueOp': {'value': 0.55, 'min': 300, 'max': 1500, 'factor': 1000}, 'QueenValueEn': {'value': 0.75, 'min': 300, 'max': 1500, 'factor': 1000}}
goal   = 0.4982928932188134
**args = {'QueenValueOp': {'value': 0.75, 'min': 300, 'max': 1500, 'factor': 1000}, 'QueenValueEn': {'value': 0.55, 'min': 300, 'max': 1500, 'factor': 1000}}
goal   = 0.4152928932188134
iter = 1
mean goal (all)   = -0.5190428932188135
mean theta (all)  = {'QueenValueOp': {'value': 649, 'min': 300, 'max': 1500, 'factor': 1000}, 'QueenValueEn': {'value': 650, 'min': 300, 'max': 1500, 'factor': 1000}}
mean goal (best)  = -0.45679289321881344
mean theta (best) = {'QueenValueOp': {'value': 650, 'min': 300, 'max': 1500, 'factor': 1000}, 'QueenValueEn': {'value': 650, 'min': 300, 'max': 1500, 'factor': 1000}}
-----------------------------------------------------------------
theta  = {'QueenValueOp': {'value': 0.6491649894205649, 'min': 300, 'max': 1500, 'factor': 1000}, 'QueenValueEn': {'value': 0.6508350105794352, 'min': 300, 'max': 1500, 'factor': 1000}}
**args = {'QueenValueOp': {'value': 0.6215593599018187, 'min': 300, 'max': 1500, 'factor': 1000}, 'QueenValueEn': {'value': 0.6784406400981814, 'min': 300, 'max': 1500, 'factor': 1000}}
goal   = 0.4165144879042711
**args = {'QueenValueOp': {'value': 0.6767706189393111, 'min': 300, 'max': 1500, 'factor': 1000}, 'QueenValueEn': {'value': 0.6232293810606889, 'min': 300, 'max': 1500, 'factor': 1000}}
goal   = 0.7495429969487214
iter = 2
mean goal (all)   = -0.5403715096213744
mean theta (all)  = {'QueenValueOp': {'value': 649, 'min': 300, 'max': 1500, 'factor': 1000}, 'QueenValueEn': {'value': 650, 'min': 300, 'max': 1500, 'factor': 1000}}
mean goal (best)  = -0.5543762611287827
mean theta (best) = {'QueenValueOp': {'value': 658, 'min': 300, 'max': 1500, 'factor': 1000}, 'QueenValueEn': {'value': 641, 'min': 300, 'max': 1500, 'factor': 1000}}
-----------------------------------------------------------------

...

-----------------------------------------------------------------
theta  = {'QueenValueOp': {'value': 0.9909013657902862, 'min': 300, 'max': 1500, 'factor': 1000}, 'QueenValueEn': {'value': 1.1444130412940967, 'min': 300, 'max': 1500, 'factor': 1000}}
**args = {'QueenValueOp': {'value': 1.0136621120592173, 'min': 300, 'max': 1500, 'factor': 1000}, 'QueenValueEn': {'value': 1.0944164042228137, 'min': 300, 'max': 1500, 'factor': 1000}}
goal   = 0.9100883878515343
**args = {'QueenValueOp': {'value': 0.9681406195213552, 'min': 300, 'max': 1500, 'factor': 1000}, 'QueenValueEn': {'value': 1.1944096783653797, 'min': 300, 'max': 1500, 'factor': 1000}}
goal   = 0.8255344903859739
iter = 99
mean goal (all)   = -0.713636343097428
mean theta (all)  = {'QueenValueOp': {'value': 1037, 'min': 300, 'max': 1500, 'factor': 1000}, 'QueenValueEn': {'value': 1262, 'min': 300, 'max': 1500, 'factor': 1000}}
mean goal (best)  = -0.819038552417642
mean theta (best) = {'QueenValueOp': {'value': 1023, 'min': 300, 'max': 1500, 'factor': 1000}, 'QueenValueEn': {'value': 1283, 'min': 300, 'max': 1500, 'factor': 1000}}
-----------------------------------------------------------------
theta  = {'QueenValueOp': {'value': 1.0160861374347858, 'min': 300, 'max': 1500, 'factor': 1000}, 'QueenValueEn': {'value': 1.178718495556525, 'min': 300, 'max': 1500, 'factor': 1000}}
**args = {'QueenValueOp': {'value': 0.9719390295545228, 'min': 300, 'max': 1500, 'factor': 1000}, 'QueenValueEn': {'value': 1.19431415311324, 'min': 300, 'max': 1500, 'factor': 1000}}
goal   = 0.6595067622492238
**args = {'QueenValueOp': {'value': 1.0602332453150487, 'min': 300, 'max': 1500, 'factor': 1000}, 'QueenValueEn': {'value': 1.1631228379998102, 'min': 300, 'max': 1500, 'factor': 1000}}
goal   = 0.6590984579389578
iter = 100
mean goal (all)   = -0.7082165582606812
mean theta (all)  = {'QueenValueOp': {'value': 1039, 'min': 300, 'max': 1500, 'factor': 1000}, 'QueenValueEn': {'value': 1248, 'min': 300, 'max': 1500, 'factor': 1000}}
mean goal (best)  = -0.819038552417642
mean theta (best) = {'QueenValueOp': {'value': 1023, 'min': 300, 'max': 1500, 'factor': 1000}, 'QueenValueEn': {'value': 1283, 'min': 300, 'max': 1500, 'factor': 1000}}
-----------------------------------------------------------------
minimum = {'QueenValueOp': {'value': 1.0381704573360553, 'min': 300, 'max': 1500, 'factor': 1000}, 'QueenValueEn': {'value': 1.2090099528221225, 'min': 300, 'max': 1500, 'factor': 1000}}

```
