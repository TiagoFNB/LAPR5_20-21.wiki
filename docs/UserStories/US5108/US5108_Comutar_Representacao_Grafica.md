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

## 4.2 Relevant Commits

**Implementation**

[SP03][US:5108[Implementation][refs issue #64] [Added commutation between 3D and 2D. Orbit is now disabled in 2D visualization and enabled in 3D visualization]

→ <<cset 022eb9f84f6f>>

[SP03][US:5108[Implementation][refs issue #64] [Added world map limits]

→ <<cset 897c5a8621af>>

# 5. Integration/Demonstration

-

# 6. Observations

-