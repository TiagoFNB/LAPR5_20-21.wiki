# US0009 - List Line Paths
=======================================

# 1. Requirements

* As a Data Administrator I want to list the paths of a Line.

This requirement must allow the Data Administrator to list the paths of a line by providing it's code.

## Special Requirements

-

## List of Data and Technological Variations

-

# 2. Analysis

## Brief Format

The Data Administrator starts the listing of Line Paths. The system requests the Line code. Data Administrator inserts the requested data. The system shows the user the paths of the Line, end of operation.

## SSD

![SSD_US0009.svg](SSD_US0009.svg)

## Complete Format

### Main Actor

* Data Administrator

## Interested Parts and their Interests

* Data Administrator: wants to check what are the paths a Line has.

## Pre-conditions

* Line with given code must exist

## Post-conditions

-

## Main Success Scenario (Basic Flux)

1. Data Administrator starts the listing of Line Paths.
2. The system requests the Line code.
3. Data Administrator inserts the requested data.
4. The system validates the code and shows the user the paths of the Line.

## Extensions (Alternative Fluxes)

 *a. Data Administrator requests to cancel the operation.
 >		Use case ends.

 3a. Minimum mandatory data missing.
 >		1. System notifies the Data Administrator the Line code is missing.
 >		2. System allows the introduction of the missing code.
 >
 		> 2a. The Data Administrator introduces the missing code. Use case continues.
 		> 2b. The Data Administrator does not introduce the missing code. Use case ends.

 4b. Introduced code does not exist.
 >		1. System notifies the Data Administrator.
 >		2. System allows the Data Administrator to change the code.
 >
 		> 2a. The Data Administrator changes the code. Use case continues.
 		> 2b. The Data Administrator does not change the code. Use case ends.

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

![SD_US0009.svg](SD_US0009.svg)

#### 3.1.2.2 Class Diagram

![CD_US0009.svg](CD_US0009.svg)

## 3.1.2.3. Rest Resource

![REST_US0009.svg](REST_US0009.svg)

### 3.1.3. XXXX


## 3.2. Applied Patterns

- The Onion Architectural Pattern was followed which implies the use of:
	* Responsability Separation
	* Inversion of dependencies
- Mappers

## 3.3. Tests 

### 3.3.1 Unit Tests

Unit Tests are found within Master Data Rede and may be run with the command "npm t" or by selecting "Jest Tests" in the debug tab of VS code(the latter method enables debugging of the tests).

### 3.3.1.1 Controller Layer

In the controller layer tests were realized with full isolation from other layers with the usage of mocks from 'jest'.

It was tested:
-If a Line was successfully obtained
-If an error coming from the database is correctly handled
-If an error coming from a local validation is correctly handled

The tests refered to are present in the file inside MasterDataRede in the repository in the following directory './MasterDataRede/src/Tests/Unitary_Tests/Line/controller/Line_GetPathsControllerTest.spec.ts'

### 3.3.1.2 Service Layer

In the service layer tests were realized with full isolation from other layers with the usage of mocks from 'jest'.

It was tested:
-If all paths of a Line were successfully listed
-If an error coming from the database is correctly handled
-If an error coming from a line non-existence validation is correctly handled
-If an error in the mapper is correctly handled

The tests refered to are present in the file inside MasterDataRede in the repository in the following directory './MasterDataRede/src/Tests/Unitary_Tests/Line/services/Line_GetPathsServiceTest.spec.ts'

### 3.3.2 Integration Tests

### 3.3.2.1 Controller layer -> Service layer -> Domain layer

Full isolation from the repository layer was achieved with the usage of mocks from 'jest'.

It was tested:
-If path list was successfully obtained when line is valid
-If path list was successfully obtained when line is valid and there are no paths associated to it
-If path list failed to obtain with an error if line does not exist
-If an error coming from the database is correctly handled

The tests refered to are present in the file inside MasterDataRede in the repository in the following directory './MasterDataRede/src/Tests/Integration_Tests/GetLinePathsTest.spec.ts'

### 3.3.2.1 System Tests

System tests were realized with the usage of postman.

It was tested:
-If path list was successfully obtained when line is valid
-If path list was successfully obtained when line is valid and there are no paths associated to it
-If path list failed to obtain with an error if line does not exist

# 4. Implementation

## 4.1. Conformity with Design Conformidade com o Design

### 4.1.1 At Application Level

Sequence diagram design was not followed due to the requirement of it's elaboration following the implementation of the use case. This unusual order was required due to the team's lack of knowledge about mongoose at the time.

## 4.2 Relevant Commits

**Implementation**
[SP01][US:0009][Implementation][refs issue #11][Implemented, route, controller, service and repository functions.]

→ <<cset eb10fd70d1bf>>

[SP01][US:0009][Implementation][refs issue #11][Added mapper to convert db path objects to fit into presentation dto.]

→ <<cset b60ff1e772da>>


**Tests**
[SP01][US:0009][Testing][refs issue #11][Added all unit tests for the use case (unit tests were necessary for the controller and the service classes)]

→ <<cset 8b93aa603336>>

[SP01][US:0009][Testing][refs issue #11][Added integration tests for the use case.]

→ <<cset 3e4b4f990ad2>>

**Review**
[SP01][US:0009][Review][refs issue #11][Changed the receiving of the id from the body of the get request to the url in itself. Fixed associated tests]

→ <<cset 47452abe77bf>>

# 5. Integration/Demonstration

-

# 6. Observações

-