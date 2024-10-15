# US0007 - List Nodes
=======================================

# 1. Requirements

* As a data administrator, I want to list network nodes. The user must be able to sort by code/name and filter the results by code/nome (eg, all nodes whose name starts with “Par”).

This requirement must allow the Data Administrator to list nodes by making an HTTP GET request with the filter and sort specification in the url.

## Special Requirements

-

## List of Data and Technological Variations

-

# 2. Analysis

## Brief Format

The Data Administrator starts the process to list nodes. The Data Administrator inputs the url with the necessaty fields (filterby, filter type, sortby). The system shows the list of nodes that following the restrictions specified by the Data Administrator


## SSD

![SSD_US0007.svg](SSD_US0007.svg)

## Complete Format

### Main Actor

* Data Administrator

## Interested Parts and their Interests

* Data Administrator: wants to create list nodes in the system given a sort and filter ( or one of them) restrictions.

## Pre-conditions

- Theres should be nodes already registered in the system

## Post-conditions

* The list of nodes is displayed.

## Main Success Scenario (Basic Flux)

1. The Data Administrator starts the process to list nodes
2.  The Data Administrator inputs the url with the necessaty fields (filterby, filter type, sortby).
3.The system shows the list of nodes that following the restrictions specified by the Data Administrator.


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



## Frequency Of Ocurrence

-

## Open Questions

-Should the system only be able to handle the request if both filter and sort restrictions are specified? I assumed that the system should handle one of both or both of them.

# 3. Design


## 3.1. Functionality Realization
        
### 3.1.1 Structural Decisions
  
- 

### 3.1.2. Implementation Views

#### 3.1.2.1 Sequence Diagram

![SD_US0007.svg](SD_0007.svg)

#### 3.1.2.2 Class Diagram

![CD_US0007.svg](CD_US0007.svg)

## 3.1.2.3. Rest Resource

![REST_US0007.svg](REST_US0007.svg)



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

-If a Node list was successfully retrieved

-If an error coming from the database is correctly handled

-If an error coming from a local  validation (of the url) is correctly handled

The tests refered to are present in the file inside MasterDataRede in the repository in the following directory './MasterDataRede/src/Tests/Unitary_Tests/Node/controller/ObtainNodeListByQueryController.spec.ts'

### 3.3.1.2 Service Layer

In the service layer tests were realized with full isolation from other layers with the usage of mocks from 'jest'.

It was tested:

-If a Node list was successfully retrieved

-If an error coming from the database is correctly handled

-If an error coming from a local  validation (of the url) is correctly handled

The tests refered to are present in the file inside MasterDataRede in the repository in the following directory './MasterDataRede/src/Tests/Unitary_Tests/Node/services/ObtainNodeService.spec.ts'


### 3.3.1.3 Repository Layer

In the repository layer tests were realized with full isolation from other layers with the usage of mocks from 'jest'.

It was tested:
-If functions from the repository layer had the expected behaviour.

The tests refered to are present in the file inside MasterDataRede in the repository in the following directory './MasterDataRede/src/Tests/Unitary_Tests/Node/repository/NodeRepositoryTest.spec.ts'

### 3.3.2 Integration Tests

### 3.3.2.1 Controller layer -> Service layer -> Domain layer

Full isolation from the repository layer was achieved with the usage of mocks from 'jest'.

It was tested:

-If a Node list was successfully retrieved by specifying both sortby , filterby and filter type restrictions

-If a Node list was successfully retrieved by specifying only  filterby and filter type restrictions

-If a Node list was successfully retrieved by specifying only  sortby restrictions

(url validation --->)

-If an error coming from only specifying filter type with filterby was correctly handled

-If an error coming from only specifying filterby with filter type was correctly handled

-If an error coming from only specifying filterby with filter type was correctly handled

-If an error coming from only  filterby and or sortby with it being by 'name' or 'shortName' was correctly handled.
-If an error coming from not specifying neither sortby, filterby and fitlertype was correctly handled.

-If an error coming from the database is correctly handled


The tests refered to are present in the file inside MasterDataRede in the repository in the following directory './MasterDataRede/src/Tests/Integration_Tests/Node/ListNodesByQuery.spec.ts'

### 3.3.2.1 System Tests

System tests were realized with the usage of postman.

It was tested:
-If a Node list was successfully retrieved by specifying both sortby , filterby and filter type restrictions

-If a Node list was successfully retrieved by specifying only  filterby and filter type restrictions

-If a Node list was successfully retrieved by specifying only  sortby restrictions

(url validation --->)
-If an error coming from only specifying filter type with filterby was correctly handled

-If an error coming from only specifying filterby with filter type was correctly handled

-If an error coming from only specifying filterby with filter type was correctly handled

-If an error coming from only  filterby and or sortby with it being by 'name' or 'shortName' was correctly handled.
-If an error coming from not specifying neither sortby, filterby and fitlertype was correctly handled.

-If an error coming from the database is correctly handled


# 4. Implementation

## 4.1. Conformity with Design

### 4.1.1 At Application Level

Some of the design decisions made during the elaboration of the sequence diagram were not followed strictly due to them being flawed, resulting in a correction of the sequence diagram.

## 4.2 Relevant Commits

[SP01][US:007][Implementation][refs issue #9] [ Use case to list nodes by filter and sort type done]

→ <<cset afcb54fd09cb>>


[SP01][US:007][Implementation] [test] [refs issue #9] [ Improved validation of the url passed to list nodes , unit tests done]

→ <<cset 11378ed05fa3>>


[SP01][US:007][Implementation] [test] [refs issue #9] [ Integration Test done for this use case]

→ <<cset cb3f04fb2591>>






# 5. Integration/Demonstration

-

# 6. Observations

-