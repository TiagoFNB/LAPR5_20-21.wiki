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

The Data Administrator starts the creation of a new driver type. The system requests the necessary data (ex., name,description). Data Administrator inserts the requested data and submits. The system validates, creates a new driver type and notifies the user of the success of the operation.


## SSD

![SSD_US5009.svg](SSD_US5009.svg)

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
3. Data Administrator inserts the requested data and submits.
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
  
- All the services are located inside services folder which is inside core folder.
- All the components have their specific folder inside the app folder

### 3.1.2. Implementation Views

#### 3.1.2.1 Sequence Diagram

![SD_US5009.svg](SD_US5009.svg)

#### 3.1.2.2 Class Diagram

![CD_US5009.svg](CD_US5009.svg)


## 3.2. Applied Patterns

- MVC : Each user story is organized into it's own corresponding Model, View and Controller. (Model is the object representation, i.e: Node, View is the UI the user sees, Controller coordinates whathever happens in the view interactions), a service is also used whenever http communication occurs.

## 3.3. Tests 

### 3.3.1 Unit Tests

- Unit Tests are found within SPA and may be run with the command "npm t".

### 3.3.1.1 Controller Layer

Tests made:

-'component should be created'

-'created a Driver Type with success'

-'create a Driver Type error ( if error comes from service)'



### 3.3.1.2 Service Layer

Tests made:

-'should be created'

-'Should create DriverType'

-'should return an error when the server returns a 404'

-'should return an error when the driver type is not sucessfully created '

-'should return a custom error when the server returns a duplicate error message'

### 3.3.1.2 Model Layer

In the domain layer tests were realized with simple validation checks with the usage of 'jest'

It was tested:

-If a DriverType was successfully created with all the correct attributes

-If a DriverType failed to create with errors in Description

-If a DriverType failed to create with errors in Name 

-If a DriverType failed to create with missing Name

-If a DriverType failed to create with missing Description


### 3.3.2 Integration Tests

### 3.3.2.1 Controller layer -> Service layer -> Domain layer

Full isolation from the repository layer was achieved with the usage of mocks from 'jest'.

It was tested:

-If a DriverType was successfully created with all the correct attributes

-If a DriverType failed to create with errors in Description

-If a DriverType failed to create with errors in Name 

-If a DriverType failed to create with missing Name

-If a DriverType failed to create with missing Description


### 3.3.2.1 E2E Tests


Tests made:

-'driver type submit successful '

-'driver type submit fail case 1, duplicated name '

-'driver type submit fail case 2, name is required '

-'driver type submit fail case 3, desc is required '


# 4. Implementation

## 4.1. Conformity with Design

### 4.1.1 At Application Level

Some of the design decisions made during the elaboration of the sequence diagram were not followed strictly due to them being flawed, resulting in a correction of the sequence diagram.

## 4.2 Relevant Commits

**Implementation**

[SP02] [US:5009] [Implementation] [ refs issue #36 ] [ Added more validations ]

→ <<cset 3c77ac24a388>>

[SP02] [US:5009] [Implementation] [ refs issue #36 ] [ Finished service and component for this use case ]

→ <<cset 42d7a247d97e>>

[SP02] [US:5009] [Implementation] [ refs issue #36 ] [ Fixed minor bugs, added validation at model level ]

→ <<cset f80a1fca0d9f>>

[SP02] [US:5009] [Testing] [ refs issue #36 ] [Added Unit, Integration and E2E tests for this use case ]

→ <<cset 572ddc9e1edd>>


# 5. Integration/Demonstration

-

# 6. Observations

-