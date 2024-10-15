# US4102 - Create a new Vehicle 
=======================================

# 1. Requirements

* As a Data Administrator I want to create a new Vehicle .

This requirement must allow the Data Administrator to create a new Vehicle by declaring his license (ex., "AA-01-AA"), type(ex.,"Electric") , vin (ex., "AP51DSF1F1D3S2566") and entry date of service (ex., "12/1/2020").

## Special Requirements

-

## List of Data and Technological Variations

-

# 2. Analysis

## Brief Format

The Data Administrator starts the creation of a new Vehicle . The system requests the necessary data (license,type,vin and entry date). Data Administrator inserts the requested data and submits. The system creates a new Vehicle  and notifies the user of the success of the operation.


## SSD

![SSD_US4102.svg](SSD_US4102.svg)

## Complete Format

### Main Actor

* Data Administrator

## Interested Parts and their Interests

* Data Administrator: wants to create a new Vehicle  so it is available in the system.

## Pre-conditions

- 

## Post-conditions

* The Vehicle  is stored in the database.

## Main Success Scenario (Basic Flux)

1. Data Administrator starts the creation of a new Vehicle .
2. The system requests the necessary data (license,type,vin and entry date).
3. Data Administrator inserts the necessary data and submits .
4. The system creates the Vehicle  and notifies the user of the operation success.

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

 4c. The system detects the introduced unique license or vin already exists in the databse.
 >		1. System notifies the Data Administrator.
 >		2. System allows the Data Administrator to change the data (step 3).
  >
 		> 2a. The Data Administrator changes the data. Use case continues.
 		> 2b. The Data Administrator does not change the data. Use case ends.

  4d. The system detects the introduced Vehicle Type does not exist in the databse.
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

![SD_US4102.svg](SD_US4102.svg)

#### 3.1.2.2 Class Diagram

![CD_US4102.svg](CD_US4102.svg)

## 3.1.2.3. Rest Resource

![REST_US4102.svg](REST_US4102.svg)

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
-If a Vehicle  was successfully created
-If an error coming from the database is correctly handled
-If an error coming from a local validation is correctly handled

The tests refered to are present in the file inside XUnitTestMDV in the repository in the following directory './XUnitTestMDV/VehicleTest/UnitTests/Controllers/RegisterVehicleControllerTest.cs'

### 3.3.1.2 Service Layer

In the service layer tests were realized with full isolation from other layers with the usage of mocks from 'Moq'.

It was tested:
-If a Vehicle  was successfully created
-If an error coming from a domain object creation is correctly handled
-If an error coming from a VehicleType non-existence validation is correctly handled

The tests refered to are present in the file inside XUnitTestMDV in the repository in the following directory './XUnitTestMDV/VehicleTest/UnitTests/Services/VehicleServiceTest.cs'

### 3.3.1.2 Domain Layer

In the domain layer tests were realized with simple validation checks with the usage of 'Moq'

It was tested:
-If a Vehicle  was successfully created with all the correct attributes
-If a Vehicle  failed to create with errors in attributes ( this was done for all attributes)

The tests refered to are present in the file inside XUnitTestMDV in the repository in the following directory './XUnitTestMDV/VehicleTest/UnitTests/Domain/VehicleTest.cs'

### 3.3.1.3 Mappers

Mappers were tested with full isolation from other layers with the usage of mocks from 'Moq'.

It was tested:
-If the functions worked correctly with all the correct attributes

The tests refered to are present in the file inside XUnitTestMDV in the repository in the following directory './XUnitTestMDV/VehicleTest/UnitTests/Mappers/VehicleMapperTest.cs'

### 3.3.2 Integration Tests

### 3.3.2.1 Controller layer -> Service layer -> Domain layer

Full isolation from the repository layer was achieved with the usage of mocks from 'Moq'.

It was tested:
-If a Vehicle was able to be created successfully
-If a Vehicle failed to create when the domain object would be invalid
-If a Vehicle failed to create if the Vehicle Type did not exist
-If a Vehicle failed to create if it's unique license or vin already exists
-If a Vehicle failed to create with an unexpected error

The tests refered to are present in the file inside XUnitTestMDV in the repository in the following directory './XUnitTestMDV/VehicleTest/IntegrationTests/RegisterVehicleTest.cs'

### 3.3.2.1 System Tests

System tests were realized with the usage of postman.

It was tested:
-If a Vehicle was successfully created when all attributes are valid
-If a Vehicle failed to create if it already exists in the database
-If a Vehicle failed to create with an error in it's attributes
-If a Vehicle failed to create if a VehicleType did not exist

# 4. Implementation

## 4.1. Conformity with Design

### 4.1.1 At Application Level

The design was strictly followed during implementation

## 4.2 Relevant Commits

**Implementation**

[SP03][US:4102[Implementation][refs issue #73 ] [Added folder structure for this use case ]

→ <<cset e14038fb0e73>>

[SP03][US:4102[Implementation][refs issue #73 ] [Started adding Classes for Domain model and ValueObjects ]

→ <<cset a696e579fd78>>

[SP03][US:4102[Implementation][refs issue #73 ] [Updated Domain class to include new and updated value objects classes made]

→ <<cset fa1914d35764>>

[SP03][US:4102[Implementation][refs issue #73 ] [Implemented Controller, Service, Repository , Mapper and Dto and added entity configuration for this use case]

→ <<cset 0b52a6566b72>>

[SP03][US:4102[Implementation][refs issue #73 ] [Updated classes to work with jwt token autorizathion. Some refactors were done]

→ <<cset 6830615de8ff>>

[SP03][US:4102[Implementation][refs issue #73 ] [ Some refactors done, moved classes to proper folder]

→ <<cset 3820b74d2cc3>>

[SP03][US:4102[Implementation][refs issue #73 ] [ Updated Controller and entity configuration]

→ <<cset f454a976a75d>>

[SP03][US:4102[Implementation][refs issue #73 ] [ Added service to obtain list of all vehicles in database]

→ <<cset fdd637fcaff1>>

**Tests**

[SP03][US:4102] [Testing][refs issue #73 ] [ Unit and Integration Tests done]

→ <<cset 626df8e3bce5>>

[SP03][US:4102[Testing][refs issue #73 ] [ Updated Unit and Integration test for model,component and service]

→ <<cset f45df374de9b>>

**Review**

[SP03][US:4102[Review][refs issue #73 ] [ Corrected some minor errors found]

→ <<cset 08883fffcda2>>

# 5. Integration/Demonstration

-

# 6. Observations

-