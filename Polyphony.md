To extend the fractal dimension measurement to polyphonic voices, we calculate the volume enclosed by m notes and the time axis, as illustrated here: https://goo.gl/73RJBC

With the simplest case of two voices, the equation for calculating the volume and area are:
![f1]

![f6]

where

![f7]

![f8]

![f9]

![f10]

[f1]: http://latex.codecogs.com/gif.latex?V=\frac{1}{2}sin^2\theta(a_0b_0+(\frac{x^2}{2}a_0(b_1-b_0)+\frac{x^2}{2}b_0(a_1-a_0)+\frac{x^3}{3}(a_1-a_0)(b_1-b_0))|^t_0)

[f6]:http://latex.codecogs.com/gif.latex?Area=\frac{1}{G}\left(U\ln\left(\left|\sqrt{1+\frac{K^2}{U}}+\frac{K}{\sqrt{U}}\right|\right)}+K\sqrt{U}\sqrt{\frac{K^2}{U}+1}\right)

[f7]:http://latex.codecogs.com/gif.latex?M=(a_0b_1-a_1b_0)cos\theta+b_0{\Delta}b+a_0{\Delta}a

[f8]:http://latex.codecogs.com/gif.latex?U=-a_0^2b_1^2+(4a_0^2-2a_0a_1)b_0b_1+(-a_1^2+4a_0a_1-4a_0^2)b_0^2)cos\theta^2+b_0(-4a_0b_1^2+(4a_1+4a_0)b_0b_1-4a_1b_0^2)cos\theta+a_0^2b_1^2-2a_0a_1b_0b_1+a_1^2b_0^2

[f9]:http://latex.codecogs.com/gif.latex?K=2(a_1-a_0)(b_1-b_0)cos\theta+(b_1-b_0)^2+(a_1-a_0)^2)x+({a_0}{b_1}-{a_1}{b_0})cos\theta+{b_0}{b_1}-{b_0}^2+{a_0}{a_1}-{a_0}^2

[f10]:http://latex.codecogs.com/gif.latex?G=2(2(a_1-a_0)(b_1-b_0)cos\theta+(b_1-b_0)^2+(a_1-a_0)^2)\sqrt{((2a_1-2a_0)b_1+(2a_0-2a_1)b_0)cos\theta+b_1^2-2b_0b_1+b_0^2+a_1^2-2a_0a_1+a_0^2}

- a0: pitch height from voice 1 at time point 0
- b0: pitch height from voice 2 at time point 0
- a1: pitch height from voice 1 at time point 1
- b1: pitch height from voice 2 at time point 1
- theta: a voice distance parameter, where we can assign different weights to different pairs of voices. For example, if we want to put more focus on changes in the inner voices of SATB, we should assign a larger theta value between S and A. 

By computing the volume using this formula (eqv to Note Mass in the monophonic case) at different zooming levels given a window, taking the ratios between the two volume values, we obtain the fractal dimension of the volume for this window. And by performing these procedures on all the windows in the piece, we obtain a time series of fractal dimensions. These are identical to the monophonic case, only with a different equation to calculate the note mass. 

Geometrically, the fractal dimensions correspond to changes between the coarser and finer surfaced volume (note mass) spanned by the polyphonic piece. In more details, first the sizes of volumes (note mass) change while the relationship between the notes in the two voices changes. Then according to the different levels of details where we examine the piece, we obtain the ratios between the volumes which are covered by a rougher surface (covered by lots of linear planes) vs by a smoother one (covered by less linear planes). 

Analytical: Although defined and derived from geometric intuitions and principles, we gladly see the obtained equation also stands on numeric grounds. First, we see different degrees of symmetric mixing (the square and cube terms) between the two voices in the obtained equation above. Second, the coefficients automatically assign larger weights (1/2) to absolute pitch and relative changes, and fewer weights (1/3) to the relative changes only term. 

We can explain our model both in geometric terms and analytically/numerically!


***


For a derivation of the calculus:
In the simplest case of theta = 90<sup>o</sup>, we compute the area of the orthogonal triangle enclosed by the two pitch axies and integrate the area of the triangle over time:
![f2] 

To integrate this polynomical, we have:
![f3]

With changing theta, we only need to project one edge of the triangle using the sin function. And because theta is irrelevant to the time, it does not change the formula of the integration, which gives us:

![f1]

In this case of the area, the initial expression can be obtained similarly:
![f4]

But the manual calculation can be so tedious that we used [automation](https://www.integral-calculator.com/) instead, which gave us:
![f5]

After simplification and analysing the terms given by the automatic calculation, we arrived at the simplified version of:
![f6]

[f2]: http://latex.codecogs.com/gif.latex?\int_{t}^{0}\frac{1}{2}(b_0(1-x)+b_1x)(a_0(1-x)+a_1x)dx
[f3]: http://latex.codecogs.com/gif.latex?Volume=\frac{1}{2}(a_0b_0+\frac{x^2}{2}a_0(b_1-b_0)+\frac{x^2}{2}b_0(a_1-a_0)+\frac{x^3}{3}(a_1-a_0)(b_1-b_0)|^t_0
[f4]: http://latex.codecogs.com/gif.latex?Area=\int_{t}^{0}\sqrt((b_0 + (b_1-b_0)x)^2+(a_0 + (a_1-a_0)x)^2dx
[f5]: http://latex.codecogs.com/gif.latex?Area=\dfrac{\left(\left(-a_0^2b_1^2+\left(4a_0^2-2a_0a_1\right)b_0b_1+\left(-a_1^2+4a_0a_1-4a_0^2\right)b_0^2\right)cos\theta^2+b_0\left(-4a_0b_1^2+\left(4a_1+4a_0\right)b_0b_1-4a_1b_0^2\right)cos\theta+a_0^2b_1^2-2a_0a_1b_0b_1+a_1^2b_0^2\right)\ln\left(\left|\sqrt{\frac{\left(\left(2\left(a_1-a_0\right)\left(b_1-b_0\right)cos\theta+\left(b_1-b_0\right)^2+\left(a_1-a_0\right)^2\right)x+\left(a_0b_1-a_1b_0\right)cos\theta+b_0b_1-b_0^2+a_0a_1-a_0^2\right)^2}{\left(-a_0^2b_1^2+\left(4a_0^2-2a_0a_1\right)b_0b_1+\left(-a_1^2+4a_0a_1-4a_0^2\right)b_0^2\right)cos\theta^2+b_0\left(-4a_0b_1^2+\left(4a_1+4a_0\right)b_0b_1-4a_1b_0^2\right)cos\theta+a_0^2b_1^2-2a_0a_1b_0b_1+a_1^2b_0^2}+1}+\frac{\left(2\left(a_1-a_0\right)\left(b_1-b_0\right)cos\theta+\left(b_1-b_0\right)^2+\left(a_1-a_0\right)^2\right)x+\left(a_0b_1-a_1b_0\right)cos\theta+b_0b_1-b_0^2+a_0a_1-a_0^2}{\sqrt{\left(-a_0^2b_1^2+\left(4a_0^2-2a_0a_1\right)b_0b_1+\left(-a_1^2+4a_0a_1-4a_0^2\right)b_0^2\right)cos\theta^2+b_0\left(-4a_0b_1^2+\left(4a_1+4a_0\right)b_0b_1-4a_1b_0^2\right)cos\theta+a_0^2b_1^2-2a_0a_1b_0b_1+a_1^2b_0^2}}\right|\right)}{2\left(2\left(a_1-a_0\right)\left(b_1-b_0\right)cos\theta+\left(b_1-b_0\right)^2+\left(a_1-a_0\right)^2\right)\sqrt{\left(\left(2a_1-2a_0\right)b_1+\left(2a_0-2a_1\right)b_0\right)cos\theta+b_1^2-2b_0b_1+b_0^2+a_1^2-2a_0a_1+a_0^2}}+\dfrac{\sqrt{\left(-a_0^2b_1^2+\left(4a_0^2-2a_0a_1\right)b_0b_1+\left(-a_1^2+4a_0a_1-4a_0^2\right)b_0^2\right)cos\theta^2+b_0\left(-4a_0b_1^2+\left(4a_1+4a_0\right)b_0b_1-4a_1b_0^2\right)cos\theta+a_0^2b_1^2-2a_0a_1b_0b_1+a_1^2b_0^2}\left(\left(2\left(a_1-a_0\right)\left(b_1-b_0\right)cos\theta+\left(b_1-b_0\right)^2+\left(a_1-a_0\right)^2\right)x+\left(a_0b_1-a_1b_0\right)cos\theta+b_0b_1-b_0^2+a_0a_1-a_0^2\right)\sqrt{\frac{\left(\left(2\left(a_1-a_0\right)\left(b_1-b_0\right)cos\theta+\left(b_1-b_0\right)^2+\left(a_1-a_0\right)^2\right)x+\left(a_0b_1-a_1b_0\right)cos\theta+b_0b_1-b_0^2+a_0a_1-a_0^2\right)^2}{\left(-a_0^2b_1^2+\left(4a_0^2-2a_0a_1\right)b_0b_1+\left(-a_1^2+4a_0a_1-4a_0^2\right)b_0^2\right)cos\theta^2+b_0\left(-4a_0b_1^2+\left(4a_1+4a_0\right)b_0b_1-4a_1b_0^2\right)cos\theta+a_0^2b_1^2-2a_0a_1b_0b_1+a_1^2b_0^2}+1}}{2\left(2\left(a_1-a_0\right)\left(b_1-b_0\right)cos\theta+\left(b_1-b_0\right)^2+\left(a_1-a_0\right)^2\right)\sqrt{\left(\left(2a_1-2a_0\right)b_1+\left(2a_0-2a_1\right)b_0\right)cos\theta+b_1^2-2b_0b_1+b_0^2+a_1^2-2a_0a_1+a_0^2}}

***

# First version (deprecated)
(Lead to main changes in Math/Integral.hs)

To extend our measurement of the visual elements of the sheet music from the monophonic to the polyphonic cases, we embark on the journey to the 2-d land: the areas enclosed by the two voices will be our new notion of "notesMass" in the polyphonic music. 

## Compute
To calculate the enclosed area, we first break the area into two types of parallelograms. We use all x values (time) from the note events to give a vertical grid. The top and bottom of the parallelograms will be lying on two adjacent vertical grid lines. Finally, the same as the way of calculating discrete integrals, we take the sum of all parallelograms. 

The first type of parallelograms is when there are no crossings of voices: the shape enclosed by the four points are trapezoids

The second type of parallelograms is when we have crossings of voices: the shape enclosed by the four points are two triangles

## Implementation

We implemented the completeOneLine and completeLineWith functions to realise the vertical griding process: 

The areaInBetween uses the completeLineWith function to make the grids. The two types of parallelograms are also computed here. 

## Music Correspondences
The intuition is similar to the one-dimensional case: when we have a rougher outline of two voices, the enclosed area will increase with the zooming levels. 

In addition, we can also analyse the notesMass time series on different zoom levels so that we can measure the amount of contrary motion, which is an important element in the music theory of counterpoint. 