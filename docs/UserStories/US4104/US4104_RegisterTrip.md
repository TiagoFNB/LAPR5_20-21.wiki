# US4104 - Register a new trip (MDV)
=======================================

# 1. Requirements

* As a Data Administrator I want to create a new trip.

This requirement must allow the Data Administrator to create a trip by declaring the path identifier, line identifier and the starting time if its ad hoc, if it's for multiple register of trips must also refer the end time and frequency.

## Special Requirements

- To create multiple trips at once must include both end time and frequency, else it will only create ad hoc.

## List of Data and Technological Variations

-

# 2. Analysis

## Brief Format

The Data Administrator starts the creation of a new trip. The system requests the necessary data (ex., path id, line id, starting time, end time and frequency). Data Administrator inserts the requested data. The system shows the user the introduced data, asking to confirm. The Data Administrator confirms. The system creates a new trip and notifies the user of the success of the operation.


## SSD

![SSD_4104.svg](SSD_4104.svg)

## Complete Format

### Main Actor

* Data Administrator

## Interested Parts and their Interests

* Data Administrator: wants to create a new trip so it is available in the system.

## Pre-conditions

- The Master Data Rede must be initialized or running in the cloud in order to retrieve information about the line and paths available in the system.

## Post-conditions

* The Trip/Trips are stored in the database.

## Main Success Scenario (Basic Flux)

1. Data Administrator starts the creation of a new trip.
2. The system requests the necessary data (line id, path id, starting time, end time, frequency).
3. Data Administrator inserts the necessary data.
4. The system validates the introduced data and asks for confirmation.
5. The Data Administrator confirms.
6. The system creates the trip and notifies the user of the operation success.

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

 5a. The system detects the introduced unique path id or line id doesn't exists in the database.
 >		1. System notifies the Data Administrator.
 >		2. System allows the Data Administrator to change the data (step 3).
  >
 		> 2a. The Data Administrator changes the data. Use case continues.
 		> 2b. The Data Administrator does not change the data. Use case ends.

  5b. The system detects the introduced starting time is higher than the end time.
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

![SD_US4104.svg](SD_4104.svg)

#### 3.1.2.2 Class Diagram

![CD_US4104.svg](CD_4104.svg)

## 3.1.2.3. Rest Resource

![REST_US4104.svg](REST_4104.svg)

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
-If an ad hoc trip was successfully created
-If multiple trips were successfully created
-If an error coming from the database is correctly handled
-If an error coming from a local validation is correctly handled

The tests refered to are present in the file inside XUnitTestMDV in the repository in the following directory './XUnitTestMDV/TripTest/UnitTests/Controllers/RegisterTripControllerTest.cs'

### 3.3.1.2 Service Layer

In the service layer tests were realized with full isolation from other layers with the usage of mocks from 'Moq'.

It was tested:
-If an ad hoc trip was successfully created
-If multiple trips were successfully created
-If an error coming from a domain object creation is correctly handled
-If an error coming from a MDR  in the path id/line id validation is correctly handled
-If an error while performing a query is correctly handled

The tests refered to are present in the file inside XUnitTestMDV in the repository in the following directory './XUnitTestMDV/TripTest/UnitTests/Services/TripServiceTest.cs'

### 3.3.1.2 Domain Layer

In the domain layer tests were realized with simple validation checks with the usage of 'Moq'

It was tested:
-If an ad hoc trip was successfully created created with all the correct attributes.
-If multiple trips were successfully created created with all the correct attributes.
-If a trip failed to create with errors in each of the parameters.

The tests refered to are present in the file inside XUnitTestMDV in the repository in the following directory './XUnitTestMDV/TripTest/UnitTests/Domain/TripTest.cs'

### 3.3.1.3 Mappers

Mappers were tested with full isolation from other layers with the usage of mocks from 'Moq'.

It was tested:
-If the functions worked correctly with all the correct attributes
-If the functions worked incorrectly with null attributes

The tests refered to are present in the file inside XUnitTestMDV in the repository in the following directory './XUnitTestMDV/TripTest/UnitTests/Mappers/TripMapperTest.cs'

### 3.3.2 Integration Tests

### 3.3.2.1 Controller layer -> Service layer -> Domain layer

Full isolation from the repository layer was achieved with the usage of mocks from 'Moq'.

It was tested:
-If an ad hoc trip was able to be created successfully
-If multiple trips were able to be created successfully
-If a Trip failed to create when the domain object would be invalid
-If a Trip failed to create if the line identifier did not exist
-If a Trip failed to create if the path identifier did not exist
-If a Trip failed to create if the starting time was incorrect
-If a Trip failed to create if the end time was incorrect
-If a Trip failed to create if the frequency was incorrect
-If a Trip failed to create with an unexpected error

The tests refered to are present in the file inside XUnitTestMDV in the repository in the following directory './XUnitTestMDV/TripTest/IntegrationTests/RegisterTripTest.cs'

### 3.3.2.1 System Tests

System tests were realized with the usage of postman.

It was tested:
-If a Trip was successfully created when all attributes are valid
-If a Trip failed to create if it already exists in the database
-If a Trip failed to create with an error in it's attributes
-If a Trip failed to create if certain parameters dont exist

# 4. Implementation

## 4.1. Conformity with Design

### 4.1.1 At Application Level

The design was strictly followed during implementation

## 4.2 Relevant Commits

**Implementation**

[SP03][US:4104[Implementation][refs issue #76 ] [ Added Get request of a path, created classes necessary to create trip in module MDV ]

→ <<cset d85a4df06fb8>>

[SP03][US:4104[Implementation][refs issue #76 ] [Fixed some bugs in UC Create Trip]

→ <<cset e57211594812>>

[SP03][US:4104[Implementation][refs issue #76 ] [Completed Use case implementation, resolved problems in addAsync to BaseRepo]

→ <<cset 83c48603dfd3>>

[SP03][US:4104][Implementation][refs issue #76 ] [Implemented Trip in order to be a doc or with a frequency]

→ <<cset 77441ad1568e>>

[SP03][US:4104[Implementation][refs issue #76 ] [Needed to change Value Objects location ]

→ <<cset 93a6ad29d816>>

[SP03][US:4104[Implementation][refs issue #76 ] [Details in access to the token authorization, added verification to allow unique trips for a specif path and starting time]

→ <<cset d0d385406612>>

[SP03][US:4104][Implementation][refs issue #76 ] [ Integration tests ]

→ <<cset bba19a1e0865>>

[SP03] [US:4104] [Implementation] [refs issue #76 ] [improved trip register according with client requests]

→ <<cset dacca8876026>>


**Tests**

[SP03] [US:4104] [Tests] [refs issue #76 ] [ Added unit tests for controller, domain, services and mapper. Also added integration test for Register Trip]

→ <<cset 1aa049f09307>>

# 5. Integration/Demonstration

-

# 6. Observations

-