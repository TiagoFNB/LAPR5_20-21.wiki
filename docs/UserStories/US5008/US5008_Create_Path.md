# US5006/US5008 - Create a new Path
=======================================

# 1. Requirements

* As a Data Administrator i want to create a new path.

This requirement must allow the Data Administrator to create a new path by declaring it's identifier (ex., "Path1"), a line name already defined (ex., “Line Green”), its type (ex., Go), and then must define multiple path segments (First node, Second node, duration and distance).

It refers and is closely intimate to [0004](./US0004/US004_Create_Path.md), US0004 acts as the backend while US5008 acts as the UI.

## Special Requirements

Must exist lines before creating path, aswell as nodes.

## List of Data and Technological Variations

-

# 2. Analysis

## Brief Format

The Data Administrator starts the creation of a new path. The system requests the necessary data (ex., identifier,line,type, and path segments). Data Administrator inserts the requested data. The system shows the user the introduced data, asking to confirm. The Data Administrator confirms. The system creates a new path and notifies the user of the success of the operation.


## SSD

![SSD_US5008.svg](SSD_US5008.svg)

## Complete Format

### Main Actor

* Data Administrator

## Interested Parts and their Interests

* Data Administrator: wants to create a new path so it is available in the system.

## Pre-conditions

- 

## Post-conditions

* The path is stored in the database.

## Main Success Scenario (Basic Flux)

1. Data Administrator starts the creation of a new path.
2. The system requests the necessary data (identifier,line,type and path segments).
3. Data Administrator inserts the necessary data.
4. The system validates the introduced data and asks for confirmation.
5. The Data Administrator confirms.
6. The system creates the path and notifies the user of the operation success.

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

 5a. The system detects the introduced unique node names for path segments doesnt exist.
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

![SD_US5008.svg](SD_US5008.svg)

#### 3.1.2.2 Class Diagram

![CD_US5008.svg](CD_US5008.svg)

## 3.2. Applied Patterns

- MVC : Each user story is organized into it's own corresponding Model, View and Controller. (Model is the object representation, i.e: Node, View is the UI the user sees, Controller coordinates whathever happens in the view interactions), a service is also used whenever http communication occurs.

## 3.3. Tests 

### 3.3.1 Unit Tests

Unit Tests are found within SPA and may be run with the command "npm t".

### 3.3.1.1 Controller Layer

In the controller layer tests were realized with full isolation from other layers with the usage of jasmine mocks

It was tested:
-If a Path was successfully created
-If an error coming from the database is correctly handled
-If an error coming from a local validation is correctly handled(Not segments defined, wrong nodes..)

The tests refered to are present in the .spec.ts file in the same folder as the .component.ts corresponding file

### 3.3.1.2 Service Layer

In the service layer tests were realized with full isolation from other layers with the usage of jasmine mocks

It was tested:
-If a path was successfully created
-If an error coming from a domain object creation is correctly handled
-If an error coming from MDR is correctly handled

The tests refered to are present in the .spec.ts file in the same folder as the .service.ts corresponding file

### 3.3.1.2 Model Layer

In the domain layer tests were realized with simple validation checks with the usage of jasmine mocks

It was tested:
-If a Path was successfully created with all the correct attributes
-If a Path failed to create with missing required attributes
-If a Path failed to create due to local validtation errors


The tests refered to are present in the .spec.ts file in the same folder as the .ts corresponding file

### 3.3.2 Integration Tests

### 3.3.2.1 Controller layer -> Service layer -> Domain layer

Full isolation from the MDR system was achieved with the usage of mocks from jasmine.

It was tested:
-If a Path was able to be created successfully
-If a Path failed to create when the domain object would be invalid
-If a Path failed to create if the identifier node was incorrect.
-If a Path failed to create path segments with wrong nodes
-If a Path failed to create if path segments did not exist

The tests refered to are present in the file inside SPA in the following directory './SPA/src/app/Tests/Integration_Tests/register-line.spec.ts'

### 3.3.2.1 E2E Tests

System tests were realized with the usage of postman.

It was tested:
-If a Path was able to be created successfully
-If a Path failed to create when the domain object would be invalid
-If a Path failed to create if the identifier node was incorrect.
-If a Path failed to create path segments with wrong nodes
-If a Path failed to create if path segments did not exist

# 4. Implementation

## 4.1. Conformity with Design

### 4.1.1 At Application Level

The design decisions were strictly followed resulting in a well structured MVC architecture.

## 4.2 Relevant Commits

**Implementation**

[SP02][US:5008][Implementation][refs issue #34] [Added component path-register, models path and pathSegments]

→ <<cset 924b7ef02a59>>

**Tests**

[SP02] [US:5008] [Testing] [ refs issue #34 ] [ Added Unit, Integration and E2E Tests for this use case ]

→ <<cset 20e1df07dccf>>

# 5. Integration/Demonstration

-

# 6. Observations

-