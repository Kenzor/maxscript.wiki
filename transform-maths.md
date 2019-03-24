# transform maths 
Let’s say that you have 4 points:
pA=[ax,ay,az]
pB=[bx,by,bz]
pC=[cx,cy,cz]
pD=[dx,dy,dz]
With these points you can define a vector, a line, a plane.

Vector:

vAB=pB-pA
vAC=pC-pA
vCD=pD-pC

Vector Normalization : length vector = 1.0

`normalize vAB`

see also : [Eric W. Weisstein. From MathWorld–A Wolfram Web Resource.]
(http://mathworld.wolfram.com/NormalizedVector.html)

Cross Product :

`cross vAB vAC`

see also : [Eric W. Weisstein. From MathWorld–A Wolfram Web Resource.]
(http://mathworld.wolfram.com/CrossProduct.html)

Dot Product :

`dot vAB vAC`
`dot (normalize vAB) (normalize vAC)`

see also : 
