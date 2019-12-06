# Galton Board
## Simulation of a Galton board in Python 3

The Galton board has 12 rows of pegs arranged in a hex pattern. That is, all the pegs are the same distance apart.
A number of balls (30) are released at the top and find their way down the board by colliding with the pegs. Once a ball reached the bottom, it is counted in one of 24 buckets and a new ball injected at the top. The ball count is reflected graphically via moving dots, as is the distribution via a fitted curve.

![](https://github.com/kenlarsen/galton/blob/master/images/Galton.png)

The physics etc. are governed by a number of constants at the top of the program.
## Math
The math is mainly centered around bouncing balls off the pegs. A separate support program is included that tests the reflection formula for a number of use cases.

![](https://github.com/kenlarsen/galton/blob/master/images/GaltonSupport2.png)

The diagram above from [GaltonSupport.py](https://github.com/kenlarsen/galton/blob/master/GaltonSupport.py) shows a ball moving from the red to the blue circle (cyan arrow). It collides with the yellow peg, and the collision point is the green circle. The red/blue vector is now reflected around the yellow/green vector (purple vectors) to give us the final location of the ball (not shown). The velocity of the ball is set to the current velocity multiplied by a dampening factor (in this case 30%) in the direction of the reflected vector (yellow). Which gives the final vector (black).
