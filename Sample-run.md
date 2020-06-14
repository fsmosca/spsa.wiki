Tyring to optimize Deuterium's queen piece values in opening and ending.
QueenValueOp 0.65 is internally multiplied by 1000, so 0.65x1000 is 650. Let's see if it is able to increase it from 650.

There are 4 games played per match before measuring the gradient. Max iteration is set to 10000.

```
PS D:\github\spsa> python game-optimizer.py QueenValueOp 0.65 QueenValueEn 0.65
parameters = QueenValueOp 0.65 QueenValueEn 0.65
read_parameters :  THETA_0 = { QueenValueEn = 0.6500; QueenValueOp = 0.6500; }
theta  = { QueenValueEn = 0.6500; QueenValueOp = 0.6500; }
**args = { QueenValueEn = 0.7500; QueenValueOp = 0.5500; }
goal   = 0.6232928932188134
**args = { QueenValueEn = 0.5500; QueenValueOp = 0.7500; }
goal   = 0.7482928932188134
gradient = { QueenValueEn = 0.0062; QueenValueOp =-0.0062; }
old_g    = { QueenValueEn = 0.0062; QueenValueOp =-0.0062; }
p        = { QueenValueEn = 0.0000; QueenValueOp = 0.0000; }
g        = { QueenValueEn = 0.0062; QueenValueOp =-0.0062; }
eta      = { QueenValueEn = 1.1000; QueenValueOp = 1.1000; }
delta    = { QueenValueEn = 0.5500; QueenValueOp = 0.5500; }
sign(g)  = { QueenValueEn = 1.0000; QueenValueOp =-1.0000; }
s        = { QueenValueEn = 0.5500; QueenValueOp =-0.5500; }
iter = 1
mean goal (all)   = -0.6857928932188134
mean theta (all)  = { QueenValueEn = 0.6500; QueenValueOp = 0.6500; }
mean goal (best)  = -0.6857928932188134
mean theta (best) = { QueenValueEn = 0.6500; QueenValueOp = 0.6500; }
-----------------------------------------------------------------

..

theta  = { QueenValueEn = 0.6932; QueenValueOp = 1.3727; }
**args = { QueenValueEn = 0.7343; QueenValueOp = 1.3870; }
goal   = 0.8671844558505939
**args = { QueenValueEn = 0.6522; QueenValueOp = 1.3584; }
goal   = 0.24290502980686246
gradient = { QueenValueEn = 0.5880; QueenValueOp =-4.0342; }
old_g    = { QueenValueEn = 1.4982; QueenValueOp =-2.0579; }
p        = { QueenValueEn = 0.8810; QueenValueOp = 8.3020; }
g        = { QueenValueEn = 0.5880; QueenValueOp =-4.0342; }
eta      = { QueenValueEn = 1.1000; QueenValueOp = 1.1000; }
delta    = { QueenValueEn = 0.0046; QueenValueOp = 2.5500; }
sign(g)  = { QueenValueEn = 1.0000; QueenValueOp =-1.0000; }
s        = { QueenValueEn = 0.0046; QueenValueOp =-2.5500; }
iter = 166
mean goal (all)   = -0.7104145971562128
mean theta (all)  = { QueenValueEn = 0.7318; QueenValueOp = 1.2306; }
mean goal (best)  = -0.8358041729960752
mean theta (best) = { QueenValueEn = 0.7374; QueenValueOp = 1.1880; }
-----------------------------------------------------------------
theta  = { QueenValueEn = 0.6926; QueenValueOp = 1.4037; }
**args = { QueenValueEn = 0.7252; QueenValueOp = 1.3550; }
goal   = 0.49255404099174754
**args = { QueenValueEn = 0.6601; QueenValueOp = 1.4524; }
goal   = 0.866925070976904
gradient = { QueenValueEn = 1.1048; QueenValueOp =-4.0152; }
old_g    = { QueenValueEn = 0.5880; QueenValueOp =-4.0342; }
p        = { QueenValueEn = 0.6496; QueenValueOp = 16.1983; }
g        = { QueenValueEn = 1.1048; QueenValueOp =-4.0152; }
eta      = { QueenValueEn = 1.1000; QueenValueOp = 1.1000; }
delta    = { QueenValueEn = 0.0051; QueenValueOp = 2.8050; }
sign(g)  = { QueenValueEn = 1.0000; QueenValueOp =-1.0000; }
s        = { QueenValueEn = 0.0051; QueenValueOp =-2.8050; }
iter = 167
mean goal (all)   = -0.7060823247854773
mean theta (all)  = { QueenValueEn = 0.7279; QueenValueOp = 1.2494; }
mean goal (best)  = -0.8357068693864493
mean theta (best) = { QueenValueEn = 0.7331; QueenValueOp = 1.2002; }
-----------------------------------------------------------------
theta  = { QueenValueEn = 0.6908; QueenValueOp = 1.4366; }
**args = { QueenValueEn = 0.6661; QueenValueOp = 1.4479; }
goal   = 0.49193967614116557
**args = { QueenValueEn = 0.7155; QueenValueOp = 1.4253; }
goal   = 0.9919061650023425
gradient = { QueenValueEn =-0.0191; QueenValueOp =-1.4028; }
old_g    = { QueenValueEn = 1.1048; QueenValueOp =-4.0152; }
p        = { QueenValueEn =-0.0211; QueenValueOp = 5.6327; }
g        = { QueenValueEn =-0.0191; QueenValueOp =-1.4028; }
eta      = { QueenValueEn = 0.5000; QueenValueOp = 1.1000; }
delta    = { QueenValueEn = 0.0026; QueenValueOp = 3.0856; }
sign(g)  = { QueenValueEn =-1.0000; QueenValueOp =-1.0000; }
s        = { QueenValueEn =-0.0026; QueenValueOp =-3.0856; }
iter = 168
mean goal (all)   = -0.7017371969161651
mean theta (all)  = { QueenValueEn = 0.7238; QueenValueOp = 1.2696; }
mean goal (best)  = -0.843950087851117
mean theta (best) = { QueenValueEn = 0.7335; QueenValueOp = 1.2090; }
-----------------------------------------------------------------
theta  = { QueenValueEn = 0.6918; QueenValueOp = 1.4721; }
**args = { QueenValueEn = 0.7213; QueenValueOp = 1.4232; }
goal   = 0.4918948205197763
**args = { QueenValueEn = 0.6623; QueenValueOp = 1.5209; }
goal   = 0.6162289596557863
function seems not decreasing
gradient = { QueenValueEn = 0.0039; QueenValueOp =-1.2753; }
old_g    = { QueenValueEn =-0.0191; QueenValueOp =-1.4028; }
p        = { QueenValueEn =-0.0001; QueenValueOp = 1.7890; }
g        = { QueenValueEn = 0.0039; QueenValueOp =-1.2753; }
eta      = { QueenValueEn = 0.5000; QueenValueOp = 1.1000; }
delta    = { QueenValueEn = 0.0013; QueenValueOp = 3.3941; }
sign(g)  = { QueenValueEn = 1.0000; QueenValueOp =-1.0000; }
s        = { QueenValueEn = 0.0013; QueenValueOp =-3.3941; }
iter = 169
mean goal (all)   = -0.7057113360254722
mean theta (all)  = { QueenValueEn = 0.7197; QueenValueOp = 1.2913; }
mean goal (best)  = -0.843950087851117
mean theta (best) = { QueenValueEn = 0.7335; QueenValueOp = 1.2090; }
-----------------------------------------------------------------
theta  = { QueenValueEn = 0.6926; QueenValueOp = 1.5099; }
**args = { QueenValueEn = 0.6630; QueenValueOp = 1.5207; }
goal   = 0.7412280542327754
**args = { QueenValueEn = 0.7222; QueenValueOp = 1.4991; }
goal   = 0.7411327969707269
gradient = { QueenValueEn = 0.0037; QueenValueOp =-1.1482; }
old_g    = { QueenValueEn = 0.0039; QueenValueOp =-1.2753; }
p        = { QueenValueEn = 0.0000; QueenValueOp = 1.4643; }
g        = { QueenValueEn = 0.0037; QueenValueOp =-1.1482; }
eta      = { QueenValueEn = 1.1000; QueenValueOp = 1.1000; }
delta    = { QueenValueEn = 0.0014; QueenValueOp = 3.7335; }
sign(g)  = { QueenValueEn = 1.0000; QueenValueOp =-1.0000; }
s        = { QueenValueEn = 0.0014; QueenValueOp =-3.7335; }
iter = 170
mean goal (all)   = -0.6971703092028548
mean theta (all)  = { QueenValueEn = 0.7154; QueenValueOp = 1.3145; }
mean goal (best)  = -0.8353692959668743
mean theta (best) = { QueenValueEn = 0.7294; QueenValueOp = 1.2362; }
----------------------------------------------------------------- 
...
```