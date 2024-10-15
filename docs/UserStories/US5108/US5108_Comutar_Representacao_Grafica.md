# US5108/US5109 - Commute Between 3D and 2D View
=======================================

# 1. Requirements

* 	Add an interaction object (i.e: a button) that allows to commute the graphic representation between 3D and 2D.
*	In 3D representation, the camera orbit command should be active, in 2D it should be inactive

This document refers to both US5108 and US5109.

## Special Requirements

-

## List of Data and Technological Variations

-

# 2. Analysis

A custom MapBox Control is to be implemented allowing the insertion of a new button that once clicked allows to commute between 2D and 3D representation.

# 3. Implementation

### 3.1 At Application Level

A Mapbox Control was implemented and it was defined that upon click of the given button, orbit was to turn off (2D) and the camera was to be put in a vertical position relative to the terrain, and upon another click it should turn on (3D) and the camera was to be put at a certain angle depending on the starting position.


# 5. Integration/Demonstration

-

# 6. Observations

-