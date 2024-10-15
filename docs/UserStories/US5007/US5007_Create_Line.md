# US5007 - Create a new Line
=======================================

# 1. Requirements

* As a Data Administrator i want to create a new line.

This requirement must allow the Data Administrator to create a new line by declaring it's code (ex., "C"), name (ex., “Line Green”) and it's terminal nodes (ex., Campanhã, ISMAI), as well as eventual restrictions on it's vehicle type and driver type.

It refers and is closely intimate to [0003](./US0003/US0003_Create_Line.md), US0003 acts as the backend while US5007 acts as the UI.

## Special Requirements

-

## List of Data and Technological Variations

-

# 2. Analysis

## Brief Format

The Data Administrator starts the creation of a new line. The system requests the necessary data (ex., code,name,terminal nodes). Data Administrator inserts the requested data. The system shows the user the introduced data, asking to confirm. The Data Administrator confirms. The system creates a new line and notifies the user of the success of the operation.


## SSD

![SSD_US5007.svg](SSD_US5007.svg)

## Complete Format

### Main Actor

* Data Administrator

## Interested Parts and their Interests

* Data Administrator: wants to create a new line so it is available in the system.

## Pre-conditions

- 

## Post-conditions

* The Line is stored in the database.

## Main Success Scenario (Basic Flux)

1. Data Administrator starts the creation of a new line.
2. The system requests the necessary data (code,name,terminal nodes, restrictions on vehicle type and driver type).
3. Data Administrator inserts the necessary data.
4. The system validates the introduced data and asks for confirmation.
5. The Data Administrator confirms.
6. The system creates the line and notifies the user of the operation success.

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

 5a. The system detects the introduced unique code already exists in the databse.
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

![SD_US5007.svg](SD_US5007.svg)

#### 3.1.2.2 Class Diagram

![CD_US5007.svg](CD_US5007.svg)

## 3.2. Applied Patterns

- MVC : Each user story is organized into it's own corresponding Model, View and Controller. (Model is the object representation, i.e: Node, View is the UI the user sees, Controller coordinates whathever happens in the view interactions), a service is also used whenever http communication occurs.

## 3.3. Tests 

### 3.3.1 Unit Tests

Unit Tests are found within SPA and may be run with the command "npm t".

### 3.3.1.1 Controller Layer

In the controller layer tests were realized with full isolation from other layers with the usage of jasmine mocks

It was tested:
-If a Line was successfully created
-If an error coming from the database is correctly handled
-If an error coming from a local validation is correctly handled

The tests refered to are present in the .spec.ts file in the same folder as the .component.ts corresponding file

### 3.3.1.2 Service Layer

In the service layer tests were realized with full isolation from other layers with the usage of jasmine mocks

It was tested:
-If a Line was successfully created
-If an error coming from a domain object creation is correctly handled
-If an error coming from MDR is correctly handled

The tests refered to are present in the .spec.ts file in the same folder as the .service.ts corresponding file

### 3.3.1.2 Model Layer

In the domain layer tests were realized with simple validation checks with the usage of jasmine mocks

It was tested:
-If a Line was successfully created with all the correct attributes
-If a Line failed to create with missing required attributes
-If a Line failed to create due to local validtation errors


The tests refered to are present in the .spec.ts file in the same folder as the .ts corresponding file

### 3.3.2 Integration Tests

### 3.3.2.1 Controller layer -> Service layer -> Domain layer

Full isolation from the MDR system was achieved with the usage of mocks from jasmine.

It was tested:
-If a Line was able to be created successfully
-If a Line failed to create when the domain object would be invalid
-If a Line failed to create if a terminal node did not exist
-If a Line failed to create if a drivertype did not exist
-If a Line failed to create if a vehicletype did not exist

The tests refered to are present in the file inside SPA in the following directory './SPA/src/app/Tests/Integration_Tests/register-line.spec.ts'

### 3.3.2.1 E2E Tests

System tests were realized with the usage of postman.

It was tested:
-If a Line was successfully created when all attributes are valid
-If a Line failed to create if it already exists in the database
-If a Line failed to create with an error in it's attributes
-If a Line failed to create if a terminal node did not exist
-If a Line failed to create if a drivertype did not exist
-If a Line failed to create if a vehicletype did not exist
-If a Line failed to create if not all of the necessary attributes in the form were filled

# 4. Implementation

## 4.1. Conformity with Design

### 4.1.1 At Application Level

The design decisions were strictly followed resulting in a well structured MVC architecture.

## 4.2 Relevant Commits

**Implementation**
[SP02][US:5007][Implementation][refs issue #32 ] [Created the page for registering a new line]

→ <<cset 1e43d562577b>>

[SP02][US:5007][Implementation][refs issue #32 ] [Created local validations for line object]

→ <<cset ee4dd53ffe89>>

[SP02][US:5007][Implementation][refs issue #32 ] [Completed the component, created associated services to obtain driver types, vehicle types lists.]

→ <<cset 8877ecdcd860>>

[SP02][US:5007][Implementation][refs issue #32] [Added communication with the MDR]

→ <<cset 833295dd72f1>>

[SP02][US:5007][Implementation][refs issue #32 ] [Substituted obtain lists of nodes/drivertypes/vehicletypes dummy functions to actual http communication to MDR.]

→ <<cset 6ba510a40151>>

**Tests**
[SP02][US:5007][Testing][refs issue #32 ] [Added unit tests to the vehicletypeservice class.]

→ <<cset e078d042045e>>

[SP02][US:5007][Testing][refs issue #32 ] [Added unit tests to the drivertypeservice class and line-actionsservice class.]

→ <<cset e77f31b0e6b0>>

[SP02][US:5007][Testing][refs issue #32 ] [Added unit tests to the the line-registration-component class.]

→ <<cset 9e7294004aeb>>

[SP02][US:5007][Testing][refs issue #32 ] [Added integration tests to the the line registration user story.]

→ <<cset 0fb8b744f186>>

[SP02][US:5007][Testing][refs issue #32 ] [Added e2e tests to the the line registration user story.]

→ <<cset d609f3762455>>

# 5. Integration/Demonstration

-

# 6. Observations

-