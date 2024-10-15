# US008 - List Lines
=======================================

# 1. Requirements

* As a Data Administrator I want to list lines and filter the results.

This requirement must allow the Data Administrator to list the lines with the filter and show the results.

## Special Requirements

-

## List of Data and Technological Variations

-

# 2. Analysis

## Brief Format

The Data Administrator starts the listing of Lines. The system requests the filter, type of filter and sort by. Data Administrator inserts the requested data. The system shows the user the list of the Lines filtered, end of operation.

## SSD

![SSD_US008.svg](SSD_US008.svg)

## Complete Format

### Main Actor

* Data Administrator

## Interested Parts and their Interests

* Data Administrator: wants to check what are the list of lines filtered.

## Pre-conditions

* filterType and sort must be 'name' or 'key'

## Post-conditions

-

## Main Success Scenario (Basic Flux)

1. The Data Administrator starts the listing of Lines.
2. The system requests the filter, type of filter and sort by.
3. Data Administrator inserts the requested data.
4. The system shows the user the list of the Lines filtered, end of operation.

## Extensions (Alternative Fluxes)

 *a. Data Administrator requests to cancel the operation.
 >		Use case ends.

 3a. Minimum mandatory data missing.
 >		1. System notifies the Data Administrator the ****
 >
 		> 1a. filter type and sort is missing.
 		> 1b. filter type isn't 'name' or 'key'.
 		> 1c. sort isn't 'name' or 'key'.
 		> 1d. filter type exists, but filter is missing.
 		> 1e. filter exists, but filter type is missing.

 >		2. System allows the introduction of the missing code.
 >
 		> 2a. The Data Administrator introduces the missing code. Use case continues.
 		> 2b. The Data Administrator does not introduce the missing code. Use case ends.

 
## Frequency Of Ocurrence

-

## Open Questions

 - It's a GET request, so there isn't interact with the system or any information sent in the request body, which lead to some question in the Brief format

 - If we get the result from the database or if we do it in memory which was obviously a bad choice to consider.

 - How should we present the information

# 3. Design

## 3.1. Functionality Realization
        
### 3.1.1 Structural Decisions
  
-

### 3.1.2. Sequence Diagram

*Master Data Rede*

![SD_US008.svg](SD_US008.svg)

## 3.2. Class Diagram

![CD_US008.svg](CD_US008.svg)

## 3.3. Rest Resource

*Master Data Rede*

![REST_US008.svg](REST_US0008.svg)


## 3.3. Applied Patterns

- The Onion Architectural Pattern was followed which implies the use of:
	* Responsability Separation
	* Inversion of dependencies
- Mappers

## 3.3. Tests 

### 3.3.1 Unit Tests

Unit Tests are found within Master Data Rede and may be run with the command "npm test" or by selecting "Jest Tests" in the debug tab of VS code(the latter method enables debugging of the tests).

### 3.3.1.1 Controller Layer

In the controller layer tests were realized with full isolation from other layers with the usage of mocks from 'jest'.

It was tested:
- If a List of Lines was successfully obtained
- If an error coming from the database is correctly handled
- If an error coming from a local validation is correctly handled

The tests refered to are present in the file inside MasterDataRede in the repository in the following directory './MasterDataRede/src/Tests/Unitary_Tests/Line/controller/Line_GetListControllerTest.spec.ts'

### 3.3.1.2 Service Layer

In the service layer tests were realized with full isolation from other layers with the usage of mocks from 'jest'.

It was tested:
- If all Lines from list were successfully listed
- If an error coming from the database is correctly handled
- If an error coming from a line non-existence validation is correctly handled
- If an error in the mapper is correctly handled

The tests refered to are present in the file inside MasterDataRede in the repository in the following directory './MasterDataRede/src/Tests/Unitary_Tests/Line/services/Line_GetListServiceTest.spec.ts'

### 3.3.2 Integration Tests

### 3.3.2.1 Controller layer -> Service layer -> Domain layer

Full isolation from the repository layer was achieved with the usage of mocks from 'jest'.

It was tested:
- If list lines was successfully obtained when query with filter is valid
- If list failed to obtain with an error if filter type different than name or key.
- If list failed to obtain with an error if sort by different than name or key.
- If list failed to obtain with an error if filter exist but not filtertype or otherwise.
- If list failed to obtain with an error if filter/filtertype and sort is missing.
- If an error coming from the database is correctly handled

The tests refered to are present in the file inside MasterDataRede in the repository in the following directory './MasterDataRede/src/Tests/Integration_Tests/GetListLinesTest.spec.ts'

### 3.3.2.1 System Tests

System tests were realized with the usage of postman.

It was tested:
- If path list was successfully obtained when line is valid
- If path list was successfully obtained when line is valid and there are no paths associated to it
- If list failed to obtain with an error if filter type different than name or key.
- If list failed to obtain with an error if sort by different than name or key.
- If list failed to obtain with an error if filter exist but not filtertype or otherwise.
- If list failed to obtain with an error if filter/filtertype and sort is missing.

# 4. Implementation

## 4.1. Conformity with Design Conformidade com o Design

### 4.1.1 At Application Level

 - Sequence diagram design was not totally followed due to the requirement of it's elaboration following the implementation of the use case. This unusual order was required due to the team's lack of knowledge about mongoose at the time.

## 4.2 Relevant Commits

**Implementation**
[SP01][US:0008][Implementation][refs issue #10][Implementation of UC of get List of Lines, created service, controller, dto and interfaces]

→ <<cset 026f3a6145e9>>

[SP01][US:0008][Implementation][refs issue #10][Implementation quality of life :)]

→ <<cset 6b80bc47d1b7>>


**Tests**
[SP01][US:008][Tests][refs issue #10][Unitary and Integration Tests completed]

→ <<cset 1ce1c2908ca7>>

# 5. Integration/Demonstration

-

# 6. Observations

-