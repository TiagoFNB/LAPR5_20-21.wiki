# US5012 - Add camera commands pan and zoom
=======================================

# 1. Requirements

This requirement allows for the camera in the 3d visualizer to both pan and zoom.

## Special Requirements

-

## List of Data and Technological Variations

-

# 2. Analysis

## Brief Format

Due to the usage of ThreeBox, which uses MapBox, the camera commands are already implemented in MapBox.

## Open Questions

-

# 3. Implementation

### 3.1 At Application Level

As pan,zoom and camera rotation were already implemented, the only necessary change (and only due to sprint 2 requirements) was to put the following code to disable the rotation:

`map.dragRotate.disable();
 map.touchZoomRotate.disableRotation();`

## 3.2 Relevant Commits

**Implementation**
[SP02][US:5012][Implementation][refs issue #40] [ Disabled orbit rotation]

→ <<cset e6c6a7d6b126>>

# 5. Integration/Demonstration

-

# 6. Observations

-