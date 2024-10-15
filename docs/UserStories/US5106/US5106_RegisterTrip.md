# US5106 - Create a new Trip (SPA)
=======================================

# 1. Requirements

* As a Data Administrator i want to create a new Trip.

This requirement must allow the Data Administrator to create a new trip by declaring the line identifier, the path identifier and the starting time if its ad hoc, if it's for multiple register of trips must also refer the end time and frequency.

It refers and is closely intimate to [US4104](./US4104/US4104_RegisterTrip.md), US4104 acts as the backend while US5106 acts as the UI.

## Special Requirements

- MDV must be running

## List of Data and Technological Variations

-

# 2. Analysis

## Brief Format

The Data Administrator starts the creation of a new trip. The system requests the necessary data (ex., path id, line id, starting time, end time, frequency). Data Administrator inserts the requested data. The system shows the user the introduced data, asking to confirm. The Data Administrator confirms. The system creates a new trip and notifies the user of the success of the operation.


## SSD

![SSD_US5106.svg](SSD_5106.svg)

## Complete Format

### Main Actor

* Data Administrator

## Interested Parts and their Interests

* Data Administrator: wants to create a new trip so it is available in the system.

## Pre-conditions

* The MDV must be running
* Lines must exist with paths associated

## Post-conditions

* The trip is stored in the database.

## Main Success Scenario (Basic Flux)

1. Data Administrator starts the creation of a new trip.
2. The system requests the necessary data (path id, line id, starting time, end time, frequency).
3. Data Administrator inserts the necessary data.
4. The system validates the introduced data and asks for confirmation.
5. The Data Administrator confirms.
6. The system creates the trip and notifies the user of the operation success.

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


  5b. The system detects the introduced path id or line id does not exist in the databse.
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

![SD_US5106.svg](SD_5106.svg)

#### 3.1.2.2 Class Diagram

![CD_US5106.svg](CD_5106.svg)

## 3.2. Applied Patterns

- MVC : Each user story is organized into it's own corresponding Model, View and Controller. (Model is the object representation that holds the introduced values, View is the UI the user sees, Controller coordinates whathever happens in the view interactions),there is also a domain object that does a few local validations, a service is also used whenever http communication occurs.

## 3.3. Tests 

### 3.3.1 Unit Tests

Unit Tests are found within SPA and may be run with the command "npm t".

### 3.3.1.1 Controller Layer

In the controller layer tests were realized with full isolation from other layers with the usage of jasmine mocks

It was tested:
-If a Trip was successfully created
-If multiple Trips were successfully created
-If an error coming from the database is correctly handled
-If an error coming from a local validation is correctly handled

The tests refered to are present in the .spec.ts file in the same folder as the .component.ts corresponding file

### 3.3.1.2 Service Layer

In the service layer tests were realized with full isolation from other layers with the usage of jasmine mocks

It was tested:
-If a Trip was successfully created
-If multiple Trips were successfully created
-If an error coming from a domain object creation is correctly handled
-If an error coming from MDV is correctly handled

The tests refered to are present in the .spec.ts file in the same folder as the .service.ts corresponding file

### 3.3.1.2 Model Layer

In the domain layer tests were realized with simple validation checks with the usage of jasmine mocks

It was tested:
-If a Trip was successfully created with all the correct attributes
-If multiple Trips were successfully created with all the correct attributes
-If a Trip failed to create with missing required attributes
-If a Trip failed to create due to local validtation errors


The tests refered to are present in the .spec.ts file in the same folder as the .ts corresponding file

### 3.3.2 Integration Tests

### 3.3.2.1 Controller layer -> Service layer -> Domain layer

Full isolation from the MDR system was achieved with the usage of mocks from jasmine.

It was tested:
-If a Trip was successfully created
-If multiple Trips were successfully created
-If Trip failed to create with the specified parameters 

The tests refered to are present in the file inside SPA in the following directory './SPA/src/app/Tests/Integration_Tests/registertrip.spec.ts'

### 3.3.2.1 E2E Tests

System tests were realized with the usage of protractor, they can be run with the command 'ng e2e' and the other systems must be running locally for the tests to run correctly.

It was tested:
-If a Trip was successfully created
-If multiple Trips were successfully created
-If a Trip failed to create if the path id or line id did not exist

# 4. Implementation

## 4.1. Conformity with Design

### 4.1.1 At Application Level

The design decisions were strictly followed resulting in a well structured MVC architecture.

## 4.2 Relevant Commits

**Implementation**

[SP03][US:5106[Implementation][refs issue #60 ] [Added trip registration component, service, model and dtos]

→ <<cset bc6e9e8e352f>>

[SP03][US:5106[Implementation][refs issue #60 ] [Fixed classes added in the previous commit]

→ <<cset cbedc1fe3e6b>>

[SP03][US:5106[Implementation][refs issue #60 ] [Completed UI, fixed details in the Dto and mapper]

→ <<cset 3bb8092907e0>>

**Tests**

[SP03][US:5106][Tests][refs issue #60 ] [IntegrationTests created class]

→ <<cset 18e3d27a6ca0>>

[SP03] [US:5106] [Tests] [refs issue #60 ] [Created e2e tests, unitary tests and integration still incomplete]

→ <<cset f81dae98b637>>

[SP03] [US:5106] [Tests] [refs issue #60] [Integration tests and component tests completed]

→ <<cset 196e613019f7>>


# 5. Integration/Demonstration

-

# 6. Observations

-