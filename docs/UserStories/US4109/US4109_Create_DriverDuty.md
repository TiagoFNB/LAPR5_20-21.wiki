# US4109 - Create a new Driver Duty
=======================================

# 1. Requirements

* As a Data Administrator I want to create a new Driver Duty.

This requirement must allow the Data Administrator to create a new driver duty by declaring it's code (ex., "0123456789") and the corresponding driver code.

It refers and is closely intimate to [US5112](./US5112/US5112_Create_DriverDuty.md), US4109 acts as the backend while US5112 acts as the UI.

## Special Requirements

-

## List of Data and Technological Variations

-

# 2. Analysis

## Brief Format

The Data Administrator starts the creation of a new driver duty. The system requests the necessary data (ex., code,driverCode). Data Administrator inserts the requested data. The system shows the user the introduced data, asking to confirm. The Data Administrator confirms. The system creates a new driver duty and notifies the user of the success of the operation.


## SSD

![SSD_US4109.svg](SSD_US4109.svg)

## Complete Format

### Main Actor

* Data Administrator

## Interested Parts and their Interests

* Data Administrator: wants to create a new driver duty so it is available in the system.

## Pre-conditions

- 

## Post-conditions

* The Driver Duty is stored in the database.

## Main Success Scenario (Basic Flux)

1. Data Administrator starts the creation of a new driver duty.
2. The system requests the necessary data (code,driverCode).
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

 5a. The system detects the introduced unique driver duty code already exists in the databse.
 >		1. System notifies the Data Administrator.
 >		2. System allows the Data Administrator to change the data (step 3).
  >
 		> 2a. The Data Administrator changes the data. Use case continues.
 		> 2b. The Data Administrator does not change the data. Use case ends.

  5b. The system detects the introduced driver code does not exist in the databse.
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
  
- Microsoft's Entity Framework was used as oposed to manual mappers to persistence

### 3.1.2. Implementation Views

#### 3.1.2.1 Sequence Diagram

![SD_US4109.svg](SD_US4109.svg)

#### 3.1.2.2 Class Diagram

![CD_US4109.svg](CD_US4109.svg)

## 3.1.2.3. Http Request

![REST_US4109.svg](REST_US4109.svg)

## 3.2. Applied Patterns

- The Onion Architectural Pattern was followed which implies the use of:
	* Responsability Separation
	* Inversion of dependencies
- Mappers

## 3.3. Tests 

### 3.3.1 Unit Tests

Unit Tests are found within Master Data Viagens and may be run by running the command "dotnet test" or by selecting "Run Tests" in the solution options of VS.

### 3.3.1.1 Controller Layer

In the controller layer tests were realized with full isolation from other layers with the usage of mocks from 'Moq'.

It was tested:
-If a Driver Duty was successfully created
-If an error coming from the database is correctly handled
-If an error coming from a local validation is correctly handled

The tests refered to are present in the file inside XUnitTestMDV in the repository in the following directory './XUnitTestMDV/DriverDutyTest/UnitTests/Controllers/RegisterDriverDutyControllerTest.cs'

### 3.3.1.2 Service Layer

In the service layer tests were realized with full isolation from other layers with the usage of mocks from 'Moq'.

It was tested:
-If a Driver Duty was successfully created
-If an error coming from a domain object creation is correctly handled
-If an error coming from a driver non-existence validation is correctly handled
-If an error while performing a query is correctly handled

The tests refered to are present in the file inside XUnitTestMDV in the repository in the following directory './XUnitTestMDV/DriverDutyTest/UnitTests/Services/DriverDutyServiceTest.cs'

### 3.3.1.2 Domain Layer

In the domain layer tests were realized with simple validation checks with the usage of 'Moq'

It was tested:
-If a Driver Duty was successfully created with all the correct attributes
-If a Driver Duty failed to create with errors in Code
-If a Driver Duty failed to create with errors in Driver Code


The tests refered to are present in the file inside XUnitTestMDV in the repository in the following directory './XUnitTestMDV/DriverDutyTest/UnitTests/Domain/DriverDutyTest.cs'

### 3.3.1.3 Mappers

Mappers were tested with full isolation from other layers with the usage of mocks from 'Moq'.

It was tested:
-If the functions worked correctly with all the correct attributes
-If the functions worked incorrectly with null attributes

The tests refered to are present in the file inside XUnitTestMDV in the repository in the following directory './XUnitTestMDV/DriverDutyTest/UnitTests/Mappers/DriverDutyMapperTest.cs'

### 3.3.2 Integration Tests

### 3.3.2.1 Controller layer -> Service layer -> Domain layer

Full isolation from the repository layer was achieved with the usage of mocks from 'Moq'.

It was tested:
-If a DriverDuty was able to be created successfully
-If a DriverDuty failed to create when the domain object would be invalid
-If a DriverDuty failed to create if the driver code did not exist
-If a DriverDuty failed to create if it's unique code already exists
-If a DriverDuty failed to create with an unexpected error

The tests refered to are present in the file inside XUnitTestMDV in the repository in the following directory './XUnitTestMDV/DriverDutyTest/IntegrationTests/RegisterDriverDutyTest.cs'

### 3.3.2.1 System Tests

System tests were realized with the usage of postman.

It was tested:
-If a DriverDuty was successfully created when all attributes are valid
-If a DriverDuty failed to create if it already exists in the database
-If a DriverDuty failed to create with an error in it's attributes
-If a DriverDuty failed to create if a driver did not exist

# 4. Implementation

## 4.1. Conformity with Design

### 4.1.1 At Application Level

The design was strictly followed during implementation

## 4.2 Relevant Commits

**Implementation**

[SP03][US:4109[Implementation][refs issue #83 ] [Added Domain objects, service, controller, repository and required mappers]

→ <<cset 2298ee5b69a3>>

[SP03][US:4109[Implementation][refs issue #83 ] [Fixed imports since drivers value objects folder was moved]

→ <<cset 1a9e2dc0ca6d>>

[SP03][US:4109[Implementation][refs issue #83 ] [Fixed validation bug in variable length, adjusted nomenclatures to follow norm ]

→ <<cset 051145aed504>>

**Tests**

[SP03][US:4109[Testing][refs issue #83 ] [Added unit and integration tests]

→ <<cset 62e92bc3dba7>>

**Review**

[SP03][US:4109[Review][refs issue #83 ] [Minor improvement, made function input less explicit lowering coupling]

→ <<cset 5e797ead8007>>

[SP03][US:4109[Review][refs issue #83 ] [Corrected bug where duplicate key exceptions weren't being recognized]

→ <<cset 100e68c15d11>>

# 5. Integration/Demonstration

-

# 6. Observations

-