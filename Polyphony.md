Tp extend the fractal dimension measurement to polyphonic voices, we calculate the volume enclosed by m notes and the time axis, as illustrated here: https://goo.gl/73RJBC

With the simplest case of two voices, the equation for calculating the volume is:
![f1]

![f2] 

![f3]

[f2]: https://latex.codecogs.com/svg.latex?y%3Dx%5E2

[f3]: http://latex.codecogs.com/gif.latex?1+sin(x)

[f1]: http://chart.apis.google.com/chart?cht=tx&chl=Area=\frac{1}{2}sin\theta(a_0b_0+\frac{x^2}{2}a_0(b_1-b_0)+\frac{x^2}{2}b_0(a_1-a_0)+\frac{x^3}{3}(a_1-a_0)(b_1-b_0)|^t_0

In this way, 
The theta in the equation is a voice distance parameter, where we control 

For a derivation of the calculus, please see at the end. 

_________________________________________Old__________________________________________
(Lead to main changes in Math/Integral.hs)

# First version (deprecated)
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