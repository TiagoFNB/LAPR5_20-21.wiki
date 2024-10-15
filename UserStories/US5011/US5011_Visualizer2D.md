# US5011 - Visualizer 2D
=======================================

# 1. Requirements

* As a Data Administrator I want to see a visualization of my network.


## Special Requirements

-

## List of Data and Technological Variations

-

# 2. Analysis

## Brief Format

The Data Administrator wants to see the visualization of his network. The system shows the visualization.


## SSD

![SSD_US5011.svg](docs/UserStories/US5011/SSD_US5011.svg)

## Complete Format

### Main Actor

* Data Administrator

## Interested Parts and their Interests

* Data Administrator: wants to view his network.

## Pre-conditions

- 

## Post-conditions


## Main Success Scenario (Basic Flux)

1. Data Administrator wants to see a visualization of his network.
2. The system shows the visualization.


# 3. Design

## 3.1. Functionality Realization
        
### 3.1.1 Structural Decisions
  
- All the services are located inside services folder which is inside core folder.
- All the components have their specific folder inside the app folder

### 3.1.2. Implementation Views

#### 3.1.2.1 Sequence Diagram

![SD_US5011.svg](docs/UserStories/US5011/SD_US5011.svg)

#### 3.1.2.2 Class Diagram

![CD_US5011.svg](docs/UserStories/US5011/CD_US5011.svg)


## 3.2. Applied Patterns

- MVC : Each user story is organized into it's own corresponding Model, View and Controller. (Model is the object representation, i.e: Node, View is the UI the user sees, Controller coordinates whathever happens in the view interactions), a service is also used whenever http communication occurs.



# 4. Implementation

## 4.1. Conformity with Design

### 4.1.1 At Application Level

Some of the design decisions made during the elaboration of the sequence diagram were not followed strictly due to them being flawed, resulting in a correction of the sequence diagram.


# 5. Integration/Demonstration

-

# 6. Observations

-