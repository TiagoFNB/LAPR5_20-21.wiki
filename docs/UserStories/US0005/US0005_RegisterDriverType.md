# US0005 - Register new Driver Type
=======================================

# 1. Requirements

* As a Data Administrator i want to register a new driver type.

This requirement must allow the Data Administrator to create a new driver type by declaring it's name (ex., "C"), description (ex., “Amateur Drivers”).
## Special Requirements

-

## List of Data and Technological Variations

-

# 2. Analysis

## Brief Format

The Data Administrator starts the creation of a new driver type. The system requests the necessary data (ex., name,description). Data Administrator inserts the requested data and send requests. The system validates, creates a new driver type and notifies the user of the success of the operation.


## SSD

![SSD_US005.svg](docs/UserStories/US0005/SSD_US005.svg)

## Complete Format

### Main Actor

* Data Administrator

## Interested Parts and their Interests

* Data Administrator: wants to create a new driver type so it is available in the system.

## Pre-conditions

- 

## Post-conditions

* The Driver Type is stored in the database.

## Main Success Scenario (Basic Flux)

1. Data Administrator starts the creation of a new Driver Type.
2. The system requests the necessary data (ex., name,description).
3. Data Administrator inserts the requested data and sends request.
4. The system validates ,creates a new driver type and notifies the user of the success of the operation.

## Extensions (Alternative Fluxes)

 *a. Data Administrator requests to cancel the operation.
 >		Use case ends.

 4a. Minimum mandatory data missing.
 >		1. System notifies the Data Administrator which data is missing.
 >		2. User can send a new request with corrected data.


 4b. Introduced data is invalid.
 >		1. System notifies the Data Administrator.
 >		2. User can send a new request with corrected data.
 

 5a. The system detects the introduced unique code already exists in the database.
 >		1. System notifies the Data Administrator.
 >		2. User can send a new request with corrected data.


## Open Questions

-

# 3. Design

## 3.1. Functionality Realization
        
### 3.1.1 Structural Decisions
  
- Followed the bulletproof folder structure, for this use case there is the following folder: Controller, Services, Interfaces, Domain, Data_Schema, Routes.

### 3.1.2. Implementation Views

#### 3.1.2.1 Sequence Diagram

![SD_US005.svg](docs/UserStories/US0005/SD_US005.svg)

#### 3.1.2.2 Class Diagram

![CD_US005.svg](docs/UserStories/US0005/CD_US005.svg)

## 3.1.2.3. Rest Resource

![REST_US005.svg](docs/UserStories/US0005/REST_US005.svg)




## 3.2. Applied Patterns

- The Onion Architectural Pattern was followed which implies the use of:
	* Responsability Separation
	* Inversion of dependencies
- Loaders
- Repository Pattern
- Mappers


## 3.3. Tests 

### 3.3.1 Unit Tests

Unit Tests are found within Master Data Rede and may be run with the command "npm t" or by selecting "Jest Tests" in the debug tab of VS code(the latter method enables debugging of the tests).

### 3.3.1.1 Controller Layer

In the controller layer tests were realized with full isolation from other layers with the usage of mocks from 'jest'.

It was tested:
-If a DriverType was successfully created

-If an error coming from the database is correctly handled

-If an error coming from a local validation is correctly handled

The tests refered to are present in the file inside MasterDataRede in the repository in the following directory './MasterDataRede/src/Tests/Unitary_Tests/DriverType/controller/RegisterDriverTypeControllerTest.spec.ts'

### 3.3.1.2 Service Layer

In the service layer tests were realized with full isolation from other layers with the usage of mocks from 'jest'.

It was tested:

-If a DriverType was successfully created.

-If an error coming from a domain object creation is correctly handled

-If an error coming from a create in repo is correctly handled

The tests refered to are present in the file inside MasterDataRede in the repository in the following directory './MasterDataRede/src/Tests/Unitary_Tests/DriverType/services/RegisterDriverTypeServiceTest.spec.ts'

### 3.3.1.2 Domain Layer

In the domain layer tests were realized with simple validation checks with the usage of 'jest'

It was tested:

-If a DriverType was successfully created with all the correct attributes

-If a DriverType was successfully created without key field ( key is optional)

-If a DriverType failed to create with errors in Description

-If a DriverType failed to create with errors in DriverTypeName 

-If a DriverType failed to create with missing DriverTypeName

-If a DriverType failed to create with missing Description



The tests refered to are present in the file inside MasterDataRede in the repository in the following directory './MasterDataRede/src/Tests/Unitary_Tests/DriverType/domain/driverTypeTest.spec.ts'

### 3.3.1.2 Repository Layer

In the repository layer tests were realized with full isolation from other layers with the usage of mocks from 'jest'.

It was tested:

-If functions from the repository layer called the dbdriver functions correctly.

The tests refered to are present in the file inside MasterDataRede in the repository in the following directory './MasterDataRede/src/Tests/Unitary_Tests/DriverType/repository/DriverTypeRepositoryTest.spec.ts'

### 3.3.2 Integration Tests

### 3.3.2.1 Controller layer -> Service layer -> Domain layer

Full isolation from the repository layer was achieved with the usage of mocks from 'jest'.

It was tested:

-If a DriverType was able to be created successfully.

-If a DriverType failed to create when the domain object would be invalid.

-If a DriverType was successfully created without key field ( key is optional).

-If a DriverType failed to created because duplicated name in database.

The tests refered to are present in the file inside MasterDataRede in the repository in the following directory './MasterDataRede/src/Tests/Integration_Tests/RegisterDriverTypeTest.spec.ts'

### 3.3.2.1 System Tests

System tests were realized with the usage of postman.

It was tested:

-If a DriverType was able to be created successfully.

-If a DriverType failed to create if it already exists in the database.

-If a DriverType failed to create with an error in it's attributes.


# 4. Implementation

## 4.1. Conformity with Design

### 4.1.1 At Application Level

Some of the design decisions made during the elaboration of the sequence diagram were not followed strictly due to them being flawed, resulting in a correction of the sequence diagram.


# 5. Integration/Demonstration

-

# 6. Observations

-