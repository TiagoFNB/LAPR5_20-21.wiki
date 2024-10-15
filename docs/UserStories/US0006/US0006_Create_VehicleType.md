# US0006 - Create a new Vehicle type
=======================================

# 1. Requirements

* As a Data Administrator i want to create a new Vehicle type.

This requirement must allow the Data Administrator to create a new Vehicle type by declaring it's name (ex., "vehicle type 1"), autonomy, cost per kilometer,currency, average speed, average consumption, fuel type (both with code or name of fuel type), and description

## Special Requirements

-

## List of Data and Technological Variations

-

# 2. Analysis

## Brief Format

The Data Administrator starts the creation of a new Vehicle type. The system requests the necessary data (ex., name,autonomyt,cost per kilometer ,currency,  average speed, average consumption, fuel type, description ). Data Administrator inserts the requested data. The system shows the user the introduced data, asking to confirm. The Data Administrator confirms. The system creates a new Vehicle type and notifies the user of the success of the operation.


## SSD

![SSD_US0006.svg](SSD_US0006.svg)

## Complete Format

### Main Actor

* Data Administrator

## Interested Parts and their Interests

* Data Administrator: wants to create a new Vehicle type so it is available in the system.

## Pre-conditions

-

## Post-conditions

* The Vehicle type is registered in the system.

## Main Success Scenario (Basic Flux)

1. Data Administrator starts the creation of a new Vehicle type.
2. The system requests the necessary data.
3. Data Administrator inserts the necessary data.
4. The system validates the introduced data and asks for confirmation.
5. The Data Administrator confirms.
6. The system creates the Vehicle type and notifies the user of the operation success.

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
 >		1. System notifies the Data Administrator with a specific mesasge and HTTP code.
 >		2. System allows the Data Administrator to change the data (step 3).
  >
 		> 2a. The Data Administrator changes the data. Use case continues.
 		> 2b. The Data Administrator does not change the data. Use case ends.

## Frequency Of Ocurrence

-

## Open Questions

-

# 3. Design

- I decided to suppoort some of most common  currencies instead of default always to EUR.

## 3.1. Functionality Realization
        
### 3.1.1 Structural Decisions
  


### 3.1.2. Implementation Views

#### 3.1.2.1 Sequence Diagram

![SD_US0006.svg](SD_0006.svg)

#### 3.1.2.2 Class Diagram

![CD_US0006.svg](CD_US0006.svg)

## 3.1.2.3. Rest Resource

![REST_US0006.svg](REST_US0006.svg)



## 3.2. Applied Patterns

- The Onion Architectural Pattern was followed which implies the use of:
	* Responsability Separation
	* Inversion of dependencies

- Mappers

- Repository Pattern

- Single responsibility principle

## 3.3. Tests 

### 3.3.1 Unit Tests

Unit Tests are found within Master Data Rede and may be run with the command "npm test" or by selecting "Jest Tests" in the debug tab of VS code(the latter method enables debugging of the tests).

### 3.3.1.1 Controller Layer

In the controller layer tests were realized with full isolation from other layers with the usage of mocks from 'jest'.

It was tested:
-If a vehicle type was successfully created

-If an error coming from the database is correctly handled

-If an error coming from a local validation is correctly handled

The tests refered to are present in the file inside MasterDataRede in the repository in the following directory './MasterDataRede/src/Tests/Unitary_Tests/VehicleType/controller/RegisterVehicleTypeController.spec.ts'

### 3.3.1.2 Service Layer

In the service layer tests were realized with full isolation from other layers with the usage of mocks from 'jest'.

It was tested:

-If a vehicle type was successfully created

-If an error coming from a domain object creation is correctly handled



The tests refered to are present in the file inside MasterDataRede in the repository in the following directory './MasterDataRede/src/Tests/Unitary_Tests/VehicleType/services/RegisterVehicleTypeService.spec.ts'

### 3.3.1.2 Domain Layer

In the domain layer tests were realized with simple validation checks with the usage of 'jest'

It was tested:
-If a vehicle type was successfully created with all the correct attributes.

-If a vehicle type was successfully when not specifing a currency ( default to EUR).

-If a vehicle type was successfully when  specifing fuel type by code .

-If a vehicle type failed to create with errors in name.

-If a vehicle type failed to create with errors in autonomy.

-If a vehicle type failed to create with errors in cost per kilometer.

-If a vehicle type failed to create with errors in average consumption.

-If a vehicle type failed to create with errors in average speed.

-If a vehicle type failed to create with errors in fuel type.




The tests refered to are present in the file inside MasterDataRede in the repository in the following directory './MasterDataRede/src/Tests/Unitary_Tests/VehicleType/domain/VehicleType.spec.ts'



### 3.3.2 Integration Tests

### 3.3.2.1 Controller layer -> Service layer -> Domain layer

Full isolation from the repository layer was achieved with the usage of mocks from 'jest'.

It was tested:
-If a vehicle type was successfully created with all the correct attributes

-If a vehicle type was successfully when not specifing a currency ( default to EUR)

-If a vehicle type was successfully when  specifing fuel type by code 

-If a vehicle type failed to create with errors in name

-If a vehicle type failed to create with errors in autonomy

-If a vehicle type failed to create with errors in cost per kilometer

-If a vehicle type failed to create with errors in average consumption

-If a vehicle type failed to create with errors in average speed

-If a vehicle type failed to create with errors in fuel type

-If a vehicle type failed to create with errors in currency

-If a  vehicle type failed to create if theres an error of duplicate key.

The tests refered to are present in the file inside MasterDataRede in the repository in the following directory './MasterDataRede/src/Tests/Integration_Tests/VehicleType/CreateVehicleType.spec.ts'

### 3.3.2.1 System Tests

System tests were realized with the usage of postman.

It was tested:
-If a vehicle type was successfully created with all the correct attributes

-If a vehicle type was successfully when not specifing a currency ( default to EUR)

-If a vehicle type was successfully when  specifing fuel type by code 

-If a vehicle type failed to create with errors in name


-If a vehicle type failed to create with errors in autonomy

-If a vehicle type failed to create with errors in cost per kilometer

-If a vehicle type failed to create with errors in average consumption

-If a vehicle type failed to create with errors in average speed

-If a vehicle type failed to create with errors in fuel type

-If a vehicle type failed to create with errors in currency

-If a  vehicle type failed to create if theres an error of duplicate key.


# 4. Implementation

## 4.1. Conformity with Design

### 4.1.1 At Application Level

Some of the design decisions made during the elaboration of the sequence diagram were not followed strictly due to them being flawed, resulting in a correction of the sequence diagram.

## 4.2 Relevant Commits



[SP01][US:006][Implementation][refs issue #8][ Create a vehicle type implementation done]

→ <<cset 266ae49b95d8>>

[SP01][US:006][Implementation][refs issue #8][ removed an unused import of an npm package that was not using and was causing bugs]

→ <<cset b5a7112e8db6>>



[SP01][US:006][Implementation][tests][refs issue #8][ added functionality for when creating a vehicle type, it is possible to pass the fuel type as code instead of name, also added tests for that]

→ <<cset f72e536743e3>>





**Tests**

[SP01][US:006][test][refs issue #8][ Unit tests for service, controller of create vehicle type and domain class of vehicle type]

→ <<cset a6a3d52b91a6>>


[SP01][US:006][tests][refs issue #8][ Integration tests for this use case]

→ <<cset 90ee8090b8f5>>

[SP01][US:006][tests][implementation][refs issue #8][ Changed vehicle type to not throw an error when description is not specified, changed tests accordingly]

→ <<cset 0feb1e586f58>>

# 5. Integration/Demonstration

-

# 6. Observations

-