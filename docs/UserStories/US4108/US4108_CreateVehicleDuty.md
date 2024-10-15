# US4108 - Create a new Vehicle Duty
=======================================

# 1. Requirements

* As a Data Administrator I want to create a new Vehicle Duty.

This requirement must allow the Data Administrator to create a new Vehicle duty by declaring it's code (ex., "0123456789") and the corresponding Vehicle license.

## Special Requirements

-

## List of Data and Technological Variations

-

# 2. Analysis

## Brief Format

The Data Administrator starts the creation of a new Vehicle duty. The system requests the necessary data (ex., code,Vehicle License). Data Administrator inserts the requested data and submits. The system creates a new Vehicle duty and notifies the user of the success of the operation.


## SSD

![SSD_US4108.svg](SSD_US4108.svg)

## Complete Format

### Main Actor

* Data Administrator

## Interested Parts and their Interests

* Data Administrator: wants to create a new Vehicle duty so it is available in the system.

## Pre-conditions

- 

## Post-conditions

* The Vehicle Duty is stored in the database.

## Main Success Scenario (Basic Flux)

1. Data Administrator starts the creation of a new Vehicle duty.
2. The system requests the necessary data (code,vehicle license).
3. Data Administrator inserts the necessary data and submits submits.
4. The system creates the Vehicle duty and notifies the user of the operation success.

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

 4c. The system detects the introduced unique Vehicle duty code already exists in the databse.
 >		1. System notifies the Data Administrator.
 >		2. System allows the Data Administrator to change the data (step 3).
  >
 		> 2a. The Data Administrator changes the data. Use case continues.
 		> 2b. The Data Administrator does not change the data. Use case ends.

  4d. The system detects the introduced Vehicle code does not exist in the databse.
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

![SD_US4108.svg](SD_US4108.svg)

#### 3.1.2.2 Class Diagram

![CD_US4108.svg](CD_US4108.svg)

## 3.1.2.3. Rest Resource

![REST_US4108.svg](REST_US4108.svg)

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
-If a Vehicle Duty was successfully created
-If an error coming from the database is correctly handled
-If an error coming from a local validation is correctly handled

The tests refered to are present in the file inside XUnitTestMDV in the repository in the following directory './XUnitTestMDV/VehicleDutyTest/UnitTests/Controllers/RegisterVehicleDutyControllerTest.cs'

### 3.3.1.2 Service Layer

In the service layer tests were realized with full isolation from other layers with the usage of mocks from 'Moq'.

It was tested:
-If a Vehicle Duty was successfully created
-If an error coming from a domain object creation is correctly handled
-If an error coming from a Vehicle non-existence validation is correctly handled
-If an error while performing a query is correctly handled

The tests refered to are present in the file inside XUnitTestMDV in the repository in the following directory './XUnitTestMDV/VehicleDutyTest/UnitTests/Services/VehicleDutyServiceTest.cs'

### 3.3.1.2 Domain Layer

In the domain layer tests were realized with simple validation checks with the usage of 'Moq'

It was tested:
-If a Vehicle Duty was successfully created with all the correct attributes
-If a Vehicle Duty failed to create with errors in Code
-If a Vehicle Duty failed to create with errors in Vehicle Code


The tests refered to are present in the file inside XUnitTestMDV in the repository in the following directory './XUnitTestMDV/VehicleDutyTest/UnitTests/Domain/VehicleDutyTest.cs'

### 3.3.1.3 Mappers

Mappers were tested with full isolation from other layers with the usage of mocks from 'Moq'.

It was tested:
-If the functions worked correctly with all the correct attributes

The tests refered to are present in the file inside XUnitTestMDV in the repository in the following directory './XUnitTestMDV/VehicleDutyTest/UnitTests/Mappers/VehicleDutyMapperTest.cs'

### 3.3.2 Integration Tests

### 3.3.2.1 Controller layer -> Service layer -> Domain layer

Full isolation from the repository layer was achieved with the usage of mocks from 'Moq'.

It was tested:
-If a VehicleDuty was able to be created successfully
-If a VehicleDuty failed to create when the domain object would be invalid
-If a VehicleDuty failed to create if the Vehicle code did not exist
-If a VehicleDuty failed to create if it's unique code already exists
-If a VehicleDuty failed to create with an unexpected error

The tests refered to are present in the file inside XUnitTestMDV in the repository in the following directory './XUnitTestMDV/VehicleDutyTest/IntegrationTests/RegisterVehicleDutyTest.cs'

### 3.3.2.1 System Tests

System tests were realized with the usage of postman.

It was tested:
-If a VehicleDuty was successfully created when all attributes are valid
-If a VehicleDuty failed to create if it already exists in the database
-If a VehicleDuty failed to create with an error in it's attributes
-If a VehicleDuty failed to create if a Vehicle did not exist

# 4. Implementation

## 4.1. Conformity with Design

### 4.1.1 At Application Level

The design was strictly followed during implementation

## 4.2 Relevant Commits

**Implementation**

[SP03][US:4108[Implementation][refs issue #80 ] [Added domain and dto classes ]

→ <<cset 0b696a32c0f3>>

[SP03][US:4108[Implementation][refs issue #80 ] [Added controller, services, mapper and repository and entity type configuration classes ]

→ <<cset 06a192bdf8b4>>

[SP03][US:4108[Implementation][refs issue #80 ] [Added transients relative to his use case ]

→ <<cset 2a286c451a3a>>

**Tests**

[SP03][US:4108[Tests][refs issue #80 ] [Unit and Integrations tests for this use cases ]

→ <<cset 9178c3dabd02>>


**Review**

[SP03][US:4108[Tests][refs issue #80 ] [ Fixed error in GET method ]

→ <<cset c2845acae8fc>>

# 5. Integration/Demonstration

-

# 6. Observations

-