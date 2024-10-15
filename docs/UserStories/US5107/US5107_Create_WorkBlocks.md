# US5107 - Create new WorkBlocks of Vehicle Duty
=======================================

# 1. Requirements

* As a Data Administrator i want to create new Workblocks of a vehicle duty.

This requirement must allow the Data Administrator to create new workblocks of a vehicle duty by indicating, the vehicle duty code, the number of blocks to create, the duration of each block, the list of trips to be affected.


It refers and is closely intimate to [US4105](./US4105/US4105_Create_WorkBlocks.md), US4105 acts as the backend while US5107 acts as the UI.

## Special Requirements

-

## List of Data and Technological Variations

-

# 2. Analysis

## Brief Format

The Data Administrator starts the creation of new workblocks of vehicle duty. The system requests the necessary data (ex., vehicle duty code,block duration, number of blocks, list of trips). Data Administrator inserts the requested data. The system shows the user the introduced data, asking to confirm. The Data Administrator confirms. The system creates a new driver duty and notifies the user of the success of the operation.


## SSD

![SSD_US5107.svg](SSD_US5107.svg)

## Complete Format

### Main Actor

* Data Administrator

## Interested Parts and their Interests

* Data Administrator: wants to create new workblocks so it is available in the system.

## Pre-conditions

- 

## Post-conditions

* The Workblocks are stored in the database.

## Main Success Scenario (Basic Flux)

1. Data Administrator starts the creation of new workblocks.
2. The system requests the necessary data (vehicle duty code, block duration, number of blocks, list of trips, generation starting time and date)).
3. Data Administrator inserts the necessary data.
4. The system validates the introduced data and asks for confirmation.
5. The Data Administrator confirms.
6. The system creates the driver duty and notifies the user of the operation success.

## Extensions (Alternative Fluxes)

 *a. Data Administrator requests to cancel the operation.
 >		Use case ends.

 4a. Minimum mandatory data missing.
 >		1. System notifies the Data Administrator which data is missing.
 >		2. System allows the introduction of the missing data.
 >
 		> 2a. The Data Administrator introduces the missing data. Use case continues.
 		> 2b. The Data Administrator does not introduce the missing data. Use case ends.

 4b. Introduced data is invalid.
 >		1. System notifies the Data Administrator.
 >		2. System allows the Data Administrator to change the data.
 >
 		> 2a. The Data Administrator changes the data. Use case continues.
 		> 2b. The Data Administrator does not change the data. Use case ends.

 5a. The system detects the workblock cannot be generated in the current situation.
 >		1. System notifies the Data Administrator.
 >		2. System allows the Data Administrator to change the data (step 3).
  >
 		> 2a. The Data Administrator changes the data. Use case continues.
 		> 2b. The Data Administrator does not change the data. Use case ends.

  5b. The system detects the introduced data does not exist in the databse.
 >		1. System notifies the Data Administrator.
 >		2. System allows the Data Administrator to change the data (step 3).
  >
 		> 2a. The Data Administrator changes the data. Use case continues.
 		> 2b. The Data Administrator does not change the data. Use case ends.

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

![SD_US5107.svg](SD_US5107.svg)

#### 3.1.2.2 Class Diagram

![CD_US5107.svg](CD_US5107.svg)

#### 3.1.2.3 Rest Resource

![REST_US5107.svg](REST_US5107.svg)

## 3.2. Applied Patterns

- MVC : Each user story is organized into it's own corresponding Model, View and Controller. (Model is the object representation that holds the introduced values, View is the UI the user sees, Controller coordinates whathever happens in the view interactions),there is also a domain object that does a few local validations, a service is also used whenever http communication occurs.

## 3.3. Tests 

### 3.3.1 Unit Tests

Unit Tests are found within SPA and may be run with the command "npm t".

### 3.3.1.1 Controller Layer

In the controller layer tests were realized with full isolation from other layers with the usage of jasmine mocks

It was tested:
-If the workblocks were successfully created
-If an error coming from the database is correctly handled
-If an error coming from a local validation is correctly handled

The tests refered to are present in the .spec.ts file in the same folder as the .component.ts corresponding file

### 3.3.1.2 Service Layer

In the service layer tests were realized with full isolation from other layers with the usage of jasmine mocks

It was tested:
-If the workblocks were successfully created
-If an error coming from a domain object creation is correctly handled
-If an error coming from MDV is correctly handled

The tests refered to are present in the .spec.ts file in the same folder as the .service.ts corresponding file

### 3.3.1.2 Model Layer

In the domain layer tests were realized with simple validation checks with the usage of jasmine mocks

It was tested:
-If the workblocks were  successfully created with all the correct attributes
-If the workblocks failed to create with missing required attributes
-If the workblocks failed to create due to local validation errors


The tests refered to are present in the .spec.ts file in the same folder as the .ts corresponding file

### 3.3.2 Integration Tests

### 3.3.2.1 Controller layer -> Service layer -> Domain layer

Full isolation from the MDR system was achieved with the usage of mocks from jasmine.

It was tested:
-If the workblocks were able to be created successfully
-If the workblocks failed to create with missing required attributes
-If the workblocks failed to create due to local validation errors

The tests refered to are present in the file inside SPA in the following directory './SPA/src/app/Tests/Integration_Tests/register-workblocks.spec.ts'

### 3.3.2.1 E2E Tests

System tests were realized with the usage of protractor, they can be run with the command 'ng e2e' and the other systems must be running locally for the tests to run correctly.

It was tested:
-If the workblocks were able to be created successfully
-If the workblocks create with missing required attributes
-If the workblocks failed due to local validation errors

# 4. Implementation

## 4.1. Conformity with Design

### 4.1.1 At Application Level

The design decisions were strictly followed resulting in a well structured MVC architecture.

## 4.2 Relevant Commits

**Implementation**
[SP03][US:5107[Implementation][refs issue #63 ][Added new route for workblocks registration. Created a dummy function in trips service to obtain the trips of a given line. Created a dummy function in workblock service to register the workblocks. Added all necessary component elements(both view and controller) for workblocks registration. Created Dto for workblock from view.]

→ <<cset ded0f868a197>>

[SP03][US:5107[Implementation][refs issue #63 ][Implemented the create workblocks service. Added necessary mappers and dtos.]

→ <<cset cb9bee371c26>>

[SP03][US:5107[Implementation][refs issue #63][Added line suggestion service. Added a way to obtain trips by Line. Added necessary mappers.]

→ <<cset 14b69b7b3578>>

**Tests**
[SP03][US:5107[Testing][refs issue #63][Added unit and integration tests.]

→ <<cset b590febcc89b>>

[SP03][US:5107[Testing][refs issue #63][Added e2e tests.]

→ <<cset 9b3be0edbeb8>>

# 5. Integration/Demonstration

-

# 6. Observations

-