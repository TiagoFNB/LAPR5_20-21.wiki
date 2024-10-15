# US5007 - Inserting of a map into the visualization module
=======================================

# 1. Requirements

* As a Data Administrator and User i want to see my network withing a map.

This requirement must allow the Data Administrator and User to visualize the network within a geographical map for a better understanding of the system.


This use case is ralted to use case 5001 as both should complent each other in visualizing the network.
## List of Data and Technological Variations

- A powerfull map framework should be used to integrate Three.js in the map, so we should not use  an api directly and isntead a library or framework for this use case.

# 2. Analysis

## Brief Format

The Data Administrator starts the visualization the the network. The system shows the network inside the map.




## Complete Format

### Main Actor

* Data Administrator
* User

## Interested Parts and their Interests

* Data Administrator: wants to check how the network is balanced.
* User: wants to see the paths he can travel on our network.
## Pre-conditions



## Post-conditions

* The network is shown inside the map.


# 3. Design

## 3.1. Functionality Realization
        
### 3.1.1 Structural Decisions
  
- We have tried many maps API's (mappa.js, harpgl, and threebox) and decided to use threebox becouse it was the one with better example to handle both three.js and the map itself and becouse it haves a better compatibility with angular and typescript than the others.
- Also threebox is very powerfull becouse it uses mapbox API which is one of the biggest maps api world wide.

- We decided not to make UML diagrams becouse the this use case was only for map insertion.

- We not only added the map but also set the zoom and coordinates of the starting location ( when page loads) to display our network in a good angule for the user to see it, and picked a good map style.


### 3.1.2. Implementation Views

#### 3.1.2.1 Sequence Diagram



#### 3.1.2.2 Class Diagram


## 3.2. Applied Patterns



## 3.3. Tests 

### 3.3.1 Unit Tests



### 3.3.1.1 Controller Layer


### 3.3.1.2 Service Layer


### 3.3.1.2 Model Layer


### 3.3.2 Integration Tests

### 3.3.2.1 Controller layer -> Service layer -> Domain layer


### 3.3.2.1 E2E Tests


# 4. Implementation

## 4.1. Conformity with Design

### 4.1.1 At Application Level



## 4.2 Relevant Commits


Rogério Alves (1171250)
[SP02] [US:5011] [Implementation] [ refs issue #39 ] [ Fixed threebox implementation, also used better style for deisgn of map , set pitch to 0 , location to porto with apropriate zoom when sum1 opens the page ]

→ <<cset bf182d993a3e>>





# 5. Integration/Demonstration

-

# 6. Observations

-