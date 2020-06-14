Tyring to optimize Deuterium's queen piece values in opening and ending.
QueenValueOp 0.65 is internally multiplied by 1000, so 0.65x1000 is 650. Let's see if it is able to increase it from 650.

There are 4 games played per match before measuring the gradient. Max iteration is set to 100 just to see the trend. Total games would be 4x100 or 400.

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
theta  = { QueenValueEn = 0.6445; QueenValueOp = 0.6555; }
**args = { QueenValueEn = 0.7182; QueenValueOp = 0.6831; }
goal   = 0.374115114013366
**args = { QueenValueEn = 0.5709; QueenValueOp = 0.6278; }
goal   = -0.000916660461050171
function seems not decreasing
gradient = { QueenValueEn =-0.0038; QueenValueOp =-0.0140; }
old_g    = { QueenValueEn = 0.0062; QueenValueOp =-0.0062; }
p        = { QueenValueEn =-0.0000; QueenValueOp = 0.0001; }
g        = { QueenValueEn =-0.0038; QueenValueOp =-0.0140; }
eta      = { QueenValueEn = 0.5000; QueenValueOp = 1.1000; }
delta    = { QueenValueEn = 0.2750; QueenValueOp = 0.6050; }
sign(g)  = { QueenValueEn =-1.0000; QueenValueOp =-1.0000; }
s        = { QueenValueEn =-0.2750; QueenValueOp =-0.6050; }
iter = 2
mean goal (all)   = -0.4361960599974857
mean theta (all)  = { QueenValueEn = 0.6473; QueenValueOp = 0.6527; }
mean goal (best)  = -0.6857928932188134
mean theta (best) = { QueenValueEn = 0.6500; QueenValueOp = 0.6500; }
-----------------------------------------------------------------
theta  = { QueenValueEn = 0.6474; QueenValueOp = 0.6614; }
**args = { QueenValueEn = 0.5911; QueenValueOp = 0.5833; }
goal   = 0.24892701319962698
**args = { QueenValueEn = 0.7037; QueenValueOp = 0.7395; }
goal   = 0.7487620488477479
gradient = { QueenValueEn =-0.1213; QueenValueOp =-0.0901; }
old_g    = { QueenValueEn =-0.0038; QueenValueOp =-0.0140; }
p        = { QueenValueEn = 0.0005; QueenValueOp = 0.0013; }
g        = { QueenValueEn =-0.1213; QueenValueOp =-0.0901; }
eta      = { QueenValueEn = 1.1000; QueenValueOp = 1.1000; }
delta    = { QueenValueEn = 0.3025; QueenValueOp = 0.6655; }
sign(g)  = { QueenValueEn =-1.0000; QueenValueOp =-1.0000; }
s        = { QueenValueEn =-0.3025; QueenValueOp =-0.6655; }
iter = 3
mean goal (all)   = -0.4570788836728862
mean theta (all)  = { QueenValueEn = 0.6473; QueenValueOp = 0.6556; }
mean goal (best)  = -0.7067826117617916
mean theta (best) = { QueenValueEn = 0.6679; QueenValueOp = 0.6798; }
-----------------------------------------------------------------
theta  = { QueenValueEn = 0.6520; QueenValueOp = 0.6692; }
**args = { QueenValueEn = 0.6745; QueenValueOp = 0.6979; }
goal   = 0.7493690536802998
**args = { QueenValueEn = 0.6294; QueenValueOp = 0.6405; }
goal   = 0.12473593871937444
gradient = { QueenValueEn =-0.5140; QueenValueOp =-0.4019; }
old_g    = { QueenValueEn =-0.1213; QueenValueOp =-0.0901; }
p        = { QueenValueEn = 0.0623; QueenValueOp = 0.0362; }
g        = { QueenValueEn =-0.5140; QueenValueOp =-0.4019; }
eta      = { QueenValueEn = 1.1000; QueenValueOp = 1.1000; }
delta    = { QueenValueEn = 0.3328; QueenValueOp = 0.7321; }
sign(g)  = { QueenValueEn =-1.0000; QueenValueOp =-1.0000; }
s        = { QueenValueEn =-0.3328; QueenValueOp =-0.7321; }
iter = 4
mean goal (all)   = -0.45207228680462397
mean theta (all)  = { QueenValueEn = 0.6485; QueenValueOp = 0.6590; }
mean goal (best)  = -0.7174292222414186
mean theta (best) = { QueenValueEn = 0.6695; QueenValueOp = 0.6844; }
-----------------------------------------------------------------
theta  = { QueenValueEn = 0.6606; QueenValueOp = 0.6806; }
**args = { QueenValueEn = 0.5923; QueenValueOp = 0.7080; }
goal   = 0.49901257363264073
**args = { QueenValueEn = 0.7289; QueenValueOp = 0.6532; }
goal   = 0.6241945849682212
gradient = { QueenValueEn =-0.2270; QueenValueOp =-0.0545; }
old_g    = { QueenValueEn =-0.5140; QueenValueOp =-0.4019; }
p        = { QueenValueEn = 0.1167; QueenValueOp = 0.0219; }
g        = { QueenValueEn =-0.2270; QueenValueOp =-0.0545; }
eta      = { QueenValueEn = 1.1000; QueenValueOp = 1.1000; }
delta    = { QueenValueEn = 0.3660; QueenValueOp = 0.8053; }
sign(g)  = { QueenValueEn =-1.0000; QueenValueOp =-1.0000; }
s        = { QueenValueEn =-0.3660; QueenValueOp =-0.8053; }
iter = 5
mean goal (all)   = -0.47397854530378547
mean theta (all)  = { QueenValueEn = 0.6509; QueenValueOp = 0.6633; }
mean goal (best)  = -0.6654873412610893
mean theta (best) = { QueenValueEn = 0.6666; QueenValueOp = 0.6831; }
-----------------------------------------------------------------
theta  = { QueenValueEn = 0.6665; QueenValueOp = 0.6891; }
**args = { QueenValueEn = 0.6832; QueenValueOp = 0.7268; }
goal   = 0.24903216584349852
**args = { QueenValueEn = 0.6499; QueenValueOp = 0.6514; }
goal   = 0.3749857087941545
function seems not decreasing
gradient = { QueenValueEn =-0.0780; QueenValueOp =-0.0152; }
old_g    = { QueenValueEn =-0.2270; QueenValueOp =-0.0545; }
p        = { QueenValueEn = 0.0177; QueenValueOp = 0.0008; }
g        = { QueenValueEn =-0.0780; QueenValueOp =-0.0152; }
eta      = { QueenValueEn = 1.1000; QueenValueOp = 1.1000; }
delta    = { QueenValueEn = 0.4026; QueenValueOp = 0.8858; }
sign(g)  = { QueenValueEn =-1.0000; QueenValueOp =-1.0000; }
s        = { QueenValueEn =-0.4026; QueenValueOp =-0.8858; }
iter = 6
mean goal (all)   = -0.44698361063962555
mean theta (all)  = { QueenValueEn = 0.6535; QueenValueOp = 0.6676; }
mean goal (best)  = -0.6654873412610893
mean theta (best) = { QueenValueEn = 0.6666; QueenValueOp = 0.6831; }
-----------------------------------------------------------------
theta  = { QueenValueEn = 0.6712; QueenValueOp = 0.6978; }
**args = { QueenValueEn = 0.6002; QueenValueOp = 0.7360; }
goal   = 0.24882440788834773
**args = { QueenValueEn = 0.7423; QueenValueOp = 0.6596; }
goal   = 0.8740269239662908
gradient = { QueenValueEn =-0.2662; QueenValueOp = 0.4198; }
old_g    = { QueenValueEn =-0.0780; QueenValueOp =-0.0152; }
p        = { QueenValueEn = 0.0208; QueenValueOp =-0.0064; }
g        = { QueenValueEn =-0.2662; QueenValueOp = 0.4198; }
eta      = { QueenValueEn = 1.1000; QueenValueOp = 0.5000; }
delta    = { QueenValueEn = 0.4429; QueenValueOp = 0.4429; }
sign(g)  = { QueenValueEn =-1.0000; QueenValueOp = 1.0000; }
s        = { QueenValueEn =-0.4429; QueenValueOp = 0.4429; }
iter = 7
mean goal (all)   = -0.46333247568072466
mean theta (all)  = { QueenValueEn = 0.6560; QueenValueOp = 0.6719; }
mean goal (best)  = -0.6952787102189754
mean theta (best) = { QueenValueEn = 0.6774; QueenValueOp = 0.6797; }
-----------------------------------------------------------------
theta  = { QueenValueEn = 0.6783; QueenValueOp = 0.6890; }
**args = { QueenValueEn = 0.7064; QueenValueOp = 0.6694; }
goal   = 0.37432276685316457
**args = { QueenValueEn = 0.6502; QueenValueOp = 0.7086; }
goal   = 0.6244133288192271
gradient = { QueenValueEn = 0.1170; QueenValueOp =-0.1484; }
old_g    = { QueenValueEn =-0.2662; QueenValueOp = 0.4198; }
p        = { QueenValueEn =-0.0311; QueenValueOp =-0.0623; }
g        = { QueenValueEn = 0.1170; QueenValueOp =-0.1484; }
eta      = { QueenValueEn = 0.5000; QueenValueOp = 0.5000; }
delta    = { QueenValueEn = 0.2214; QueenValueOp = 0.2214; }
sign(g)  = { QueenValueEn = 1.0000; QueenValueOp =-1.0000; }
s        = { QueenValueEn = 0.2214; QueenValueOp =-0.2214; }
iter = 8
mean goal (all)   = -0.4678369222001586
mean theta (all)  = { QueenValueEn = 0.6588; QueenValueOp = 0.6741; }
mean goal (best)  = -0.6864205375440069
mean theta (best) = { QueenValueEn = 0.6740; QueenValueOp = 0.6833; }
-----------------------------------------------------------------
theta  = { QueenValueEn = 0.6749; QueenValueOp = 0.6925; }
**args = { QueenValueEn = 0.6495; QueenValueOp = 0.6289; }
goal   = 0.7497863471548605
**args = { QueenValueEn = 0.7003; QueenValueOp = 0.7561; }
goal   = 0.6236309242749363
gradient = { QueenValueEn = 0.2164; QueenValueOp =-0.0210; }
old_g    = { QueenValueEn = 0.1170; QueenValueOp =-0.1484; }
p        = { QueenValueEn = 0.0253; QueenValueOp = 0.0031; }
g        = { QueenValueEn = 0.2164; QueenValueOp =-0.0210; }
eta      = { QueenValueEn = 1.1000; QueenValueOp = 1.1000; }
delta    = { QueenValueEn = 0.2436; QueenValueOp = 0.2436; }
sign(g)  = { QueenValueEn = 1.0000; QueenValueOp =-1.0000; }
s        = { QueenValueEn = 0.2436; QueenValueOp =-0.2436; }
iter = 9
mean goal (all)   = -0.49215600147957417
mean theta (all)  = { QueenValueEn = 0.6606; QueenValueOp = 0.6761; }
mean goal (best)  = -0.6864781571781853
mean theta (best) = { QueenValueEn = 0.6742; QueenValueOp = 0.6852; }
-----------------------------------------------------------------
theta  = { QueenValueEn = 0.6704; QueenValueOp = 0.6949; }
**args = { QueenValueEn = 0.6552; QueenValueOp = 0.7341; }
goal   = 0.12413253209592323
**args = { QueenValueEn = 0.6856; QueenValueOp = 0.6558; }
goal   = 0.7496130473674362
gradient = { QueenValueEn =-1.2158; QueenValueOp = 0.5082; }
old_g    = { QueenValueEn = 0.2164; QueenValueOp =-0.0210; }
p        = { QueenValueEn =-0.2631; QueenValueOp =-0.0107; }
g        = { QueenValueEn =-1.2158; QueenValueOp = 0.5082; }
eta      = { QueenValueEn = 0.5000; QueenValueOp = 0.5000; }
delta    = { QueenValueEn = 0.1218; QueenValueOp = 0.1218; }
sign(g)  = { QueenValueEn =-1.0000; QueenValueOp = 1.0000; }
s        = { QueenValueEn =-0.1218; QueenValueOp = 0.1218; }
iter = 10
mean goal (all)   = -0.4866276803047848
mean theta (all)  = { QueenValueEn = 0.6616; QueenValueOp = 0.6780; }
mean goal (best)  = -0.6922176926499353
mean theta (best) = { QueenValueEn = 0.6752; QueenValueOp = 0.6825; }
-----------------------------------------------------------------
theta  = { QueenValueEn = 0.6807; QueenValueOp = 0.6897; }
 
...
```