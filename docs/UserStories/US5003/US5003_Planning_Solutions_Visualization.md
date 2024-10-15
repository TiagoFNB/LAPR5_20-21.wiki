# US5003 - Planning Solutions Visualization
=======================================

# 1. Requirements

* As a Manager I want to be able to Visualize the solution to the driver change algorithms

This requirement must allow the Manager to view the solutions of the algorithms by selecting which algorithm, declaring the starting time and the initial and destination nodes.

## Special Requirements

-

## List of Data and Technological Variations

-

# 2. Analysis

## Brief Format

The Manager starts the viewing of the solutions. The system requests the necessary data (algorithm,starting time,initial and destination nodes).  The Manager inputs the data. The system presents the solutions to the Manager.

## SSD

![US5003SSD.svg](US5003SSD.svg)

## Complete Format

### Main Actor

* Manager

## Interested Parts and their Interests

* Manager: wants to view the algorithm solutions to be able to create the driver schedules.

## Pre-conditions

- 

## Post-conditions

-

## Main Success Scenario (Basic Flux)

1. Manager starts the viewing of the solutions.
2. The system requests the necessary data (algorithm,starting time,initial and destination nodes). 
3. Manager inputs the data.
4. The system presents the solutions to the Manager.

## Extensions (Alternative Fluxes)

 4a. Minimum mandatory data missing.
 >		1. System notifies the Manager which data is missing.
 >		2. System allows the introduction of the missing data.
 >
 		> 2a. The Manager introduces the missing data. Use case continues.
 		> 2b. The Manager does not introduce the missing data. Use case ends.

 4b. Introduced data is invalid.
 >		1. System notifies the Manager.
 >		2. System allows the Manager to change the data.
 >
 		> 2a. The Manager changes the data. Use case continues.
 		> 2b. The Manager does not change the data. Use case ends.

## Frequency Of Ocurrence

-

## Open Questions

-

# 3. Design

## 3.1. Functionality Realization
        
### 3.1.1 Structural Decisions
  
-

### 3.1.2. Implementation Views

#### 3.1.2.1 Sequence Diagram

![US5003SD.svg](US5003SD.svg)

#### 3.1.2.2 Class Diagram

![US5003CD.svg](US5003CD.svg)



## 3.2. Applied Patterns

- MVC : Each user story is organized into it's own corresponding Model, View and Controller. (Model is the object representation, i.e: Node, View is the UI the user sees, Controller coordinates whathever happens in the view interactions), a service is also used whenever http communication occurs.

## 3.3. Tests 

### 3.3.1 Unit Tests

Unit Tests are found within SPA and may be run with the command "npm t".

### 3.3.1.1 Controller Layer

In the controller layer tests were realized with full isolation from other layers with the usage of jasmine mocks

It was tested:
-If results are successfully obtained
-If an error coming from the Planning system is correctly handled

The tests refered to are present in the .spec.ts file in the same folder as the .component.ts corresponding file

### 3.3.1.2 Service Layer

In the service layer tests were realized with full isolation from other layers with the usage of jasmine mocks

It was tested:
-If results are successfully obtained
-If the json is correctly converted
-If an error coming from the Planning system is correctly handled

The tests refered to are present in the .spec.ts file in the same folder as the .service.ts corresponding file


### 3.3.1 Unit Tests

### 3.3.1.1 Controller layer 

Full isolation of Controller was achieved using Jasmine test framework / mocks

It was tested:
-If the results are handled properly when they are obtained successfully
-If an error from the service was handled correctly
-If an error from a local validation is handled correctly

### 3.3.1.2 Service layer 

Full isolation of Service was achieved using Jasmine test framework / mocks

It was tested:
-If the results are handled properly when they are obtained successfully
-If an error from the prolog server


### 3.3.2 Integration Tests

### 3.3.2.1 Controller layer -> Service layer

Full isolation from the MDR system was achieved with the usage of mocks from jasmine.

It was tested:
-If the results are obtained successfully
-If an error from the Planning system is handled correctly
-If an error from a local validation is handled correctly

The tests refered to are present in the file inside SPA in the following directory './SPA/src/app/Tests/Integration_Tests/register-line.spec.ts'



# 4. Implementation

## 4.1. Conformity with Design

### 4.1.1 At Application Level

The design decisions were strictly followed resulting in a well structured MVC architecture.

## 4.2 Relevant Commits




[SP02][US:5003][Implementation][refs issue #28 ] [Implementation of the UI for the visualization.]

→ <<cset b1ff201d2ed0>>

[SP02][US:3003][tests][refs issue #28] [ Algorithm to suggest nodes names for planning SPA]

→ <<cset 0b3cd28af799>>


[SP02][US:5003][Implementation][refs issue #28] [ added method to allow visualization of prolog algorithms in SPA]

→ <<cset c1787ae05eb6>>


[SP02][US:5003][Implementation][refs issue #28] [ fixed a small bug that was origination some errors in chrome console due to be refreshing nodes list on keyup event when name of start node or end node was not yet defined ex: clicking backspace to clear or caps lock at begining)

→ <<cset bbcb4057e621>>


[SP02][US:5003][Tests][refs issue #28] [ Added basic unit tests]

→ <<cset 8d8c62361aa6>>


[SP02][US:5003][Implementation][refs issue #28 ] [Ui is now connected to planning and displays correctly it's results.]

→ <<cset 923ea4c1bd97>>


[SP02][US:5003][Implementation][refs issue #28] [ implemented visualization for BF algorithm results in SPA]

→ <<cset aa151159c8c0>>


[SP02][US:5003][Implementation][refs issue #28] [Added function that allows server to stop]

→ <<cset 874eb386d653>>


[SP02][US:5003][Implementation][refs issue #28] [ added cors to MDR]

→ <<cset 076ff406f015>>


[SP02][US:5003][Implementation][refs issue #28] [ added new planning without codification]




# 5. Integration/Demonstration

-

# 6. Observations

-