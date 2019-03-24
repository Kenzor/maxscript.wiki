# transform maths

see the [Original cgsociety thread](https://forums.cgsociety.org/t/geometrical-calculations-points-lines-planes-intersections-distances-angles/) for more info

Let’s say that you have 4 points:
* pA=[ax,ay,az]
* pB=[bx,by,bz]
* pC=[cx,cy,cz]
* pD=[dx,dy,dz]
With these points you can define a vector, a line, a plane.

Vectors
* vAB=pB-pA
* vAC=pC-pA
* vCD=pD-pC

Vector Normalization : length vector = 1.0

`normalize vAB`

see also (http://mathworld.wolfram.com/NormalizedVector.html)

Cross Product :

`cross vAB vAC`

see also (http://mathworld.wolfram.com/CrossProduct.html)

Dot Product :

```
dot vAB vAC
dot (normalize vAB) (normalize vAC)
```

see also : 
