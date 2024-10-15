# US0003 - Create a new Line
=======================================

# 1. Requirements

* As a Data Administrator i want to create a new line.

This requirement must allow the Data Administrator to create a new line by declaring it's code (ex., "C"), name (ex., “Line Green”) and it's terminal nodes (ex., Campanhã, ISMAI), as well as eventual restrictions on it's vehicle type and driver type.

## Special Requirements

-

## List of Data and Technological Variations

-

# 2. Analysis

## Brief Format

The Data Administrator starts the creation of a new line. The system requests the necessary data (ex., code,name,terminal nodes). Data Administrator inserts the requested data. The system shows the user the introduced data, asking to confirm. The Data Administrator confirms. The system creates a new line and notifies the user of the success of the operation.


## SSD

![SSD_US0003.svg](docs/UserStories/US0003/SSD_US0003.svg)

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

![SD_US0003.svg](docs/UserStories/US0003/SD_US0003.svg)

#### 3.1.2.2 Class Diagram

![CD_US0003.svg](docs/UserStories/US0003/CD_US0003.svg)

## 3.1.2.3. Rest Resource

![REST_US0003.svg](docs/UserStories/US0003/REST_US0003.svg)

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
-If a Line was successfully created
-If an error coming from the database is correctly handled
-If an error coming from a local validation is correctly handled

The tests refered to are present in the file inside MasterDataRede in the repository in the following directory './MasterDataRede/src/Tests/Unitary_Tests/Line/controller/Line_ControllerTest.spec.ts'

### 3.3.1.2 Service Layer

In the service layer tests were realized with full isolation from other layers with the usage of mocks from 'jest'.

It was tested:
-If a Line was successfully created
-If an error coming from a domain object creation is correctly handled
-If an error coming from a node non-existence validation is correctly handled
-If an error coming from a drivertype non-existence validation is correctly handled
-If an error coming from a vehicletype non-existence validation is correctly handled
-If an error while performing a query is correctly handled

The tests refered to are present in the file inside MasterDataRede in the repository in the following directory './MasterDataRede/src/Tests/Unitary_Tests/Line/services/Line_CreateServiceTest.spec.ts'

### 3.3.1.2 Domain Layer

In the domain layer tests were realized with simple validation checks with the usage of 'jest'

It was tested:
-If a Line was successfully created with all the correct attributes
-If a Line failed to create with errors in LineCode
-If a Line failed to create with errors in LineName
-If a Line failed to create with errors in Line Color
-If a Line failed to create with errors in a Terminal Node
-If a Line failed to create with errors in a DriverType
-If a Line failed to create with errors in a VehicleType


The tests refered to are present in the file inside MasterDataRede in the repository in the following directory './MasterDataRede/src/Tests/Unitary_Tests/Line/domain/Line.spec.ts'

### 3.3.1.3 Repository Layer

In the repository layer tests were realized with full isolation from other layers with the usage of mocks from 'jest'.

It was tested:
-If functions from the repository layer called the db functions correctly

The tests refered to are present in the file inside MasterDataRede in the repository in the following directory './MasterDataRede/src/Tests/Unitary_Tests/Line/repository/LineRepositoryTest.spec.ts'

### 3.3.2 Integration Tests

### 3.3.2.1 Controller layer -> Service layer -> Domain layer

Full isolation from the repository layer was achieved with the usage of mocks from 'jest'.

It was tested:
-If a Line was able to be created successfully
-If a Line failed to create when the domain object would be invalid
-If a Line failed to create if a terminal node did not exist
-If a Line failed to create if a drivertype did not exist
-If a Line failed to create if a vehicletype did not exist

The tests refered to are present in the file inside MasterDataRede in the repository in the following directory './MasterDataRede/src/Tests/Integration_Tests/CreateLineTest.spec.ts'

### 3.3.2.1 System Tests

System tests were realized with the usage of postman.

It was tested:
-If a Line was successfully created when all attributes are valid
-If a Line failed to create if it already exists in the database
-If a Line failed to create with an error in it's attributes
-If a Line failed to create if a terminal node did not exist
-If a Line failed to create if a drivertype did not exist
-If a Line failed to create if a vehicletype did not exist

# 4. Implementation

## 4.1. Conformity with Design

### 4.1.1 At Application Level

Some of the design decisions made during the elaboration of the sequence diagram were not followed strictly due to them being flawed, resulting in a correction of the sequence diagram.


# 5. Integration/Demonstration

-

# 6. Observations

-