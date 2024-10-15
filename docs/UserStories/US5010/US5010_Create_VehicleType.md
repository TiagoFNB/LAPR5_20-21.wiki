# US5007 - Create a new vehicle type
=======================================

# 1. Requirements

* As a Data Administrator i want to create a new vehicle type.

This requirement must allow the Data Administrator to create a new Vehicle type by declaring it's name (ex., "vehicle type 1"), autonomy, cost per kilometer,currency, average speed, average consumption, fuel type (both with code or name of fuel type), and description

It refers and is closely intimate to [0006](../US0006/US0006_Create_VehicleType.md), US0006 acts as the backend while US5010 acts as the UI.

## Special Requirements

-

## List of Data and Technological Variations

-

# 2. Analysis

## Brief Format

The Data Administrator starts the creation of a new Vehicle type. The system requests the necessary data (ex., name,autonomyt,cost per kilometer ,currency,  average speed, average consumption, fuel type, description ). Data Administrator inserts the requested data. The system shows the user the introduced data, asking to confirm. The Data Administrator confirms. The system creates a new Vehicle type and notifies the user of the success of the operation.


## SSD

![US5010SSD.svg](US5010SSD.svg)

## Complete Format

### Main Actor

* Data Administrator

## Interested Parts and their Interests

* Data Administrator: wants to create a new Vehicle type so it is available in the system.

## Pre-conditions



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

## 3.1. Functionality Realization
        
### 3.1.1 Structural Decisions
  
-For selecting the fuel type and currency we opted for presenting the user a combo box for an easy and safe selection of this fields.


### 3.1.2. Implementation Views

#### 3.1.2.1 Sequence Diagram

![US5010SD.svg](US5010SD.svg)

#### 3.1.2.2 Class Diagram

![US5010CD.svg](US5010CD.svg)

## 3.2. Applied Patterns

- MVC : Each user story is organized into it's own corresponding Model, View and Controller. (Model is the object representation, i.e: Node, View is the UI the user sees, Controller coordinates whathever happens in the view interactions), a service is also used whenever http communication occurs.
-IOD : Inversion of Dependency is used as the service is injected into the component.

## 3.3. Tests 

### 3.3.1 Unit Tests

Unit Tests are found within SPA and may be run with the command "npm t".

### 3.3.1.1 Controller Layer

In the controller layer tests were realized with full isolation from other layers with the usage of jasmine mocks

It was tested:
-If a vehicle type was successfully created

-If an error coming from the database is correctly handled

-If an error coming from a local validation is correctly handled

The tests refered to are present in the .spec.ts file in the same folder as the .component.ts corresponding file

### 3.3.1.2 Service Layer

In the service layer tests were realized with full isolation from other layers with the usage of jasmine mocks

It was tested:


-If a vehicle type was successfully created

-If an error coming from a domain object creation is correctly handled

-If an error coming from a local validation is correctly handled

The tests refered to are present in the .spec.ts file in the same folder as the .service.ts corresponding file

### 3.3.1.2 Model Layer

In the domain layer tests were realized with simple validation checks with the usage of jasmine mocks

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


The tests refered to are present in the .spec.ts file in the same folder as the .ts corresponding file

### 3.3.2 Integration Tests

### 3.3.2.1 Controller layer -> Service layer -> Domain layer

Full isolation from the MDR system was achieved with the usage of mocks from jasmine.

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


The tests refered to are present in the file inside SPA in the following directory './SPA/src/app/Tests/Integration_Tests/register-line.spec.ts'

### 3.3.2.1 E2E Tests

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

The design decisions were strictly followed resulting in a well structured MVC architecture.

## 4.2 Relevant Commits


[SP02][US:5010][Implementation][refs issue #37] [ implemented use case for register vehicle type in the SPA ]

→ <<cset b46dfbb21f09>>


[SP02][US:5010][Implementation][refs issue #37] [ improved implementation for use case register vehicle types]

→ <<cset 37c6d26f924a>>


[SP02][US:5010][tests][refs issue #37] [unit tests for use case register vehicle types]

→ <<cset c94c2cb6ec1d>>


[SP02][US:5010][tests][refs issue #37] [Integration and E2E tests for register vehicle type]

→ <<cset 58f0767f68c9>>







# 5. Integration/Demonstration

-

# 6. Observations

-