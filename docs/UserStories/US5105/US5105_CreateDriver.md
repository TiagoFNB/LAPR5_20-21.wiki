# US5105 - Create a new Driver
=======================================

# 1. Requirements

* As a Data Administrator I want to create a new Driver.

This requirement must allow the Data Administrator to create a new Driver by declaring his mechanographic number, name, birth date, citizen card number, fiscal number, type, entry date, departure date(optional), license and license date.

## Special Requirements

-

## List of Data and Technological Variations

-

# 2. Analysis

## Brief Format

The Data Administrator starts the creation of a new Driver. The system requests the necessary data. Data Administrator inserts the requested data and submits. The system creates a new Driver and notifies the user of the success of the operation.


## SSD

![SSD_US5105.svg](SSD_US5105.svg)

## Complete Format

### Main Actor

* Data Administrator

## Interested Parts and their Interests

* Data Administrator: wants to create a new Driver so it is available in the system.

## Pre-conditions

- 

## Post-conditions

* The Driver is stored in the database.

## Main Success Scenario (Basic Flux)

1. Data Administrator starts the creation of a new Driver.
2. The system requests the necessary data.
3. Data Administrator inserts the necessary data and submits submits.
4. The system creates the Driver and notifies the user of the operation success.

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

 4c. The system detects the introduced a unique attribute already exists in the databse.
 >		1. System notifies the Data Administrator.
 >		2. System allows the Data Administrator to change the data (step 3).
  >
 		> 2a. The Data Administrator changes the data. Use case continues.
 		> 2b. The Data Administrator does not change the data. Use case ends.

  4d. The system detects the introduced Driver Type does not exist in the database.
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

### 3.1.2. Implementation Views

#### 3.1.2.1 Sequence Diagram

![SD_US5105.svg](SD_US5105.svg)

#### 3.1.2.2 Class Diagram

![CD_US5105.svg](CD_US5105.svg)

## 3.2. Applied Patterns

MVC : Each user story is organized into it's own corresponding Model, View and Controller. (Model is the object representation that holds the introduced values, View is the UI the user sees, Controller coordinates whathever happens in the view interactions),there is also a domain object that does a few local validations, a service is also used whenever http communication occurs.


## 3.3. Tests 

### 3.3.1 Unit Tests


### 3.3.1.1 Controller Layer

In the controller layer tests were realized with full isolation from other layers with the usage of mocks from jasmine mocks.

It was tested:
-If a Driver was successfully created
-If an error coming from the database is correctly handled
-If an error coming from a local validation is correctly handled

### 3.3.1.2 Service Layer

In the service layer tests were realized with full isolation from other layers with the usage of mocks from jasmine mocks.

It was tested:
-If a Driver was successfully created
-If an error coming from a domain object creation is correctly handled
-If an error coming from MDR is correctly handled

### 3.3.1.2 Domain Layer

In the domain layer tests were realized with simple validation checks with the usage of jasmine mocks

It was tested:
-If a Driver was successfully created with all the correct attributes
-If a Driver was successfully created without the optional attributes
-If a Driver failed to create with errors in attributes
-If a Driver failed to create due to missing required attributes


### 3.3.1.3 Mappers

Mappers were tested with full isolation from other layers with the usage of mocks from jasmine mocks.

It was tested:
-If the functions worked correctly with all the correct attributes

### 3.3.2 Integration Tests

### 3.3.2.1 Controller layer -> Service layer -> Domain layer

Full isolation from the repository layer was achieved with the usage of mocks from jasmine mocks.

It was tested:
-If a Driver was able to be created successfully
-If a Driver failed to create when the domain object would be invalid
-If a Driver failed to create if the driver type did not exist
-If a Driver failed to create if it's unique attributes already exists
-If a Driver failed to create with an unexpected error

### 3.3.2.1 E2E Tests

System tests were realized with the usage of protractor

It was tested:
-If a Driver was successfully created when all attributes are valid
-If a Driver failed to create if it already exists in the database
-If a Driver failed to create with an error in it's attributes


# 4. Implementation

## 4.1. Conformity with Design

### 4.1.1 At Application Level

The design was strictly followed during implementation

## 4.2 Relevant Commits

**Implementation**

[SP03][US:5105[Implementation][refs issue #58 ] [Added component and template ]

→ <<cset 5f4c54862119>>

[SP03][US:5105[Implementation][refs issue #58 ] [Added service, mapper, models and dto for this use case. ]

→ <<cset bf7af40612ca>>

[SP03][US:5105[Implementation][refs issue #58 ] [Updated model,dto,component,template and service to represent the new changes made to entity attributes]

→ <<cset 2be7abbcc70b>>


**Tests**

[SP03][US:5105[Testing][refs issue #58 ] [Unit tests and integration tests for this use case]

→ <<cset 29f3a625e3bf>>

[SP03][US:5105[Tests][refs issue #58 ] [E2E Test for this use case]

→ <<cset de86fd9303f6>>


**Review**

[SP03][US:5105][Review][refs issue #58 ] [Updated stylesheet ]

→ <<cset 7eb8e6ffb966>>

# 5. Integration/Demonstration

-

# 6. Observations

-