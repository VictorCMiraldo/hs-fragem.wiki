(Lead to main changes in Math/Integral.hs)

# Two voices
To extend our measurement of the visual elements of the sheet music from the monophonic to the polyphonic cases, we embark on the journey to the 2-d land: the areas enclosed by the two voices will be our new notion of "notesMass" in the polyphonic music. 

# Compute
To calculate the enclosed area, we first break the area into two types of parallelograms. We use all x values (time) from the note events to give a vertical grid. The top and bottom of the parallelograms will be lying on two adjacent vertical grid lines. Finally, the same as the way of calculating discrete integrals, we take the sum of all parallelograms. 

The first type of parallelograms is when there are no crossings of voices: the shape enclosed by the four points are trapezoids

The second type of parallelograms is when we have crossings of voices: the shape enclosed by the four points are two triangles

## Implementation

We implemented the completeOneLine and completeLineWith functions to realise the vertical griding process: 

The areaInBetween uses the completeLineWith function to make the grids. The two types of parallelograms are also computed here. 

# Music Correspondences
The intuition is similar to the one-dimensional case: when we have a rougher outline of two voices, the enclosed area will increase with the zooming levels. 

In addition, we can also analyse the notesMass time series on different zoom levels so that we can measure the amount of contrary motion, which is an important element in the music theory of counterpoint. 