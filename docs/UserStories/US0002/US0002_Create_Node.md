# US0002 - Create a new Node
=======================================

# 1. Requirements

* As a Data Administrator i want to create a new node.

This requirement must allow the Data Administrator to create a new node by declaring it's name (ex., "Name1"), short name (ex., “shortname1”) and it's coordinates (ex., latitude: 50, longitude:40), if it is or not a depot or a relief point, the crew travel time duration and its corresponding node.

## Special Requirements

-

## List of Data and Technological Variations

-

# 2. Analysis

## Brief Format

The Data Administrator starts the creation of a new node. The system requests the necessary data (ex., name,shortname,coordinates, if it is or not a depot or relief point). Data Administrator inserts the requested data. The system shows the user the introduced data, asking to confirm. The Data Administrator confirms. The system creates a new Node and notifies the user of the success of the operation.


## SSD

![SSD_US0002.svg](docs/UserStories/US0002/SSD_US0002.svg)

## Complete Format

### Main Actor

* Data Administrator

## Interested Parts and their Interests

* Data Administrator: wants to create a new node so it is available in the system.

## Pre-conditions

- If the user specifies a crew travel time reference node that is not that the node itself, then it already must exists on the system.

## Post-conditions

* The Node is registered in the system.

## Main Success Scenario (Basic Flux)

1. Data Administrator starts the creation of a new node.
2. The system requests the necessary data (short name,name,coordinates, if it is or not a depot and or relief point, the crew travel time duration and its reference node).
3. Data Administrator inserts the necessary data.
4. The system validates the introduced data and asks for confirmation.
5. The Data Administrator confirms.
6. The system creates the node and notifies the user of the operation success.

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

-Should the system assume that, if the data administrator dont specifie if the node is a depot or a relief point, it should be not any of this? Or should the request to create a new node be invalid?

# 3. Design

## 3.1. Functionality Realization
        
### 3.1.1 Structural Decisions
  
- 

### 3.1.2. Implementation Views

#### 3.1.2.1 Sequence Diagram

![SD_US0002.svg](docs/UserStories/US0002/SD_0002.svg)

#### 3.1.2.2 Class Diagram

![CD_US0002.svg](docs/UserStories/US0002/CD_US0002.svg)

## 3.1.2.3. Rest Resource

![REST_US0002.svg](docs/UserStories/US0002/REST_US0002.svg)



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
-If a Node was successfully created

-If an error coming from the database is correctly handled

-If an error coming from a local validation is correctly handled

The tests refered to are present in the file inside MasterDataRede in the repository in the following directory './MasterDataRede/src/Tests/Unitary_Tests/Node/controller/RegisterNodeController.spec.ts'

### 3.3.1.2 Service Layer

In the service layer tests were realized with full isolation from other layers with the usage of mocks from 'jest'.

It was tested:

-If a Node was successfully created

-If an error coming from a domain object creation is correctly handled

-If an error coming from a crewTravelTime reference node non-existence validation is correctly handled

-If an error while performing a query is correctly handled

The tests refered to are present in the file inside MasterDataRede in the repository in the following directory './MasterDataRede/src/Tests/Unitary_Tests/Node/services/RegisterNodeService.spec.ts'

### 3.3.1.2 Domain Layer

In the domain layer tests were realized with simple validation checks with the usage of 'jest'

It was tested:

-If a Node was successfully created with all the correct attributes

-If a Node failed to create with errors in name

-If a Node failed to create with errors in short name

-If a Node failed to create with errors in coordinates

-If a Node failed to create with errors in node type (depot, relief point, crew travel time and its reference node)



The tests refered to are present in the file inside MasterDataRede in the repository in the following directory './MasterDataRede/src/Tests/Unitary_Tests/Node/domain/Node.spec.ts'

### 3.3.1.3 Repository Layer

In the repository layer tests were realized with full isolation from other layers with the usage of mocks from 'jest'.

It was tested:
-If functions from the repository layer had the expected behaviour.

The tests refered to are present in the file inside MasterDataRede in the repository in the following directory './MasterDataRede/src/Tests/Unitary_Tests/Node/repository/NodeRepositoryTest.spec.ts'

### 3.3.2 Integration Tests

### 3.3.2.1 Controller layer -> Service layer -> Domain layer

Full isolation from the repository layer was achieved with the usage of mocks from 'jest'.

It was tested:
-If a Node was able to be created successfully

-If a Node failed to create when the domain object would be invalid
-If a Node failed to create if a crew travel time reference node didnt exist
-If a Node failed to be created becouse of duplicate key(shortName).
-If a Node failed to create if theres a specification for crew travel time duration but node is not a depot nor a relief point
-If a Node failed to create if theres a specification for crew travel time reference node but theres no specification for crew travel time duration

The tests refered to are present in the file inside MasterDataRede in the repository in the following directory './MasterDataRede/src/Tests/Integration_Tests/Node/CreateNode.spec.ts'

### 3.3.2.1 System Tests

System tests were realized with the usage of postman.

It was tested:

-If a Node was successfully created when all attributes are present and valid

-If a Node was successfully created when only necessary attributes are present and are valid

-If a Node failed to create if it already exists in the database

-If a Node failed to create with an error in it's attributes

-If a Node failed to create if a crew travel time reference node didnt exist

-If a Node failed to create if theres a specification for crew travel time duration but node is not a depot nor a relief point

-If a Node failed to create if theres a specification for crew travel time reference node but theres no specification for crew travel time duration


# 4. Implementation

## 4.1. Conformity with Design

### 4.1.1 At Application Level

Some of the design decisions made during the elaboration of the sequence diagram were not followed strictly due to them being flawed, resulting in a correction of the sequence diagram.

# 5. Integration/Demonstration

-

# 6. Observations

-