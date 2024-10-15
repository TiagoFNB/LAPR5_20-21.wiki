# US0004 - Create a new Path
=======================================

# 1. Requirements

* As a Data Administrator i want to define a new path with type go or return from a line.

This requirement must allow the Data Administrator to create a new path by declaring it's key (ex., "path1"), line that it belongs, it's line code (ex., “Line Green”), what type of path it is (ex., "Go" or "Return"), it's Path Segments which is an array of object. Each object must refer 2 nodes shortname, duration and distance (ex., {node1:"shortname1",node2:"shortname2", duration:60, distance:100}), finally it's optional to check if it's isEmpty or not

## Special Requirements
- The Line must exist, as well as the nodes that belong to each path segment.

## List of Data and Technological Variations

-

# 2. Analysis

## Brief Format

The Data Administrator starts to define the new path. The system requests the necessary data (ex., key, line, type, pathSegments, isEmpty). Data Administrator inserts the requested data. The system creates a new path and notifies the user of the success of the operation.


## Questions

We had doubts about the implementation and how to refer the pathSegments in a Path, which it should or not have an identity. With this in mind we had doubts, as well about the fact if the line should have arrays with all the paths, or if the path should have the identity of the line he belongs.

## SSD

![SSD_US004.svg](SSD_US004.svg)

## Complete Format

### Main Actor

* Data Administrator

## Interested Parts and their Interests

* Data Administrator: wants to create a new path so it is available in the system.

## Pre-conditions

 - Must create nodes and lines before define path


## Post-conditions

* The path is stored in the database.

## Main Success Scenario (Basic Flux)

1. The Data Administrator starts to define the new path
2. The system requests the necessary data (ex., key, line, type, pathSegments, isEmpty).
3. Data Administrator inserts the requested data.
4. The system creates a new path and notifies the user of the success of the operation.

## Extensions (Alternative Fluxes)

 *a. Data Administrator requests to cancel the operation.
 >		Use case ends.

3a. The system detects the introduced unique code already exists in the database.
 >		1. System notifies the Data Administrator.
 >		2. System allows the Data Administrator to change the data (step 3).
  >
 		> 2a. The Data Administrator changes the data. Use case continues.
 		> 2b. The Data Administrator does not change the data. Use case ends.

3b. The system detects the introduced line or nodes code dont exists in the database.
 >		1. System notifies the Data Administrator.
 >		2. System allows the Data Administrator to change the data (step 3).
  >
 		> 2a. The Data Administrator changes the data. Use case continues.
 		> 2b. The Data Administrator does not change the data. Use case ends.


 3c. Minimum mandatory data missing.
 >		1. System notifies the Data Administrator which data is missing.
 >		2. System allows the introduction of the missing data.
 >
 		> 2a. The Data Administrator introduces the missing data. Use case continues.
 		> 2b. The Data Administrator does not introduce the missing data. Use case ends.

 3d. Introduced data is invalid.
 >		1. System notifies the Data Administrator.
 >		2. System allows the Data Administrator to change the data.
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
 - We decided to do the pathSegments as an element of the Path. We didn't identify it as a diferent root from another agregate.


### 3.1.2. Implementation Views

#### 3.1.2.1 Sequence Diagram

![SD_US004.svg](SD_US004.svg)

#### 3.1.2.2 Class Diagram

![CD_US004.svg](CD_US004.svg)

## 3.1.2.3. Rest Resource

![REST_US004.svg](REST_US004.svg)

### 3.1.3. XXXX


## 3.2. Applied Patterns

- The Onion Architectural Pattern was followed which implies the use of:
	* Responsability Separation
	* Inversion of dependencies


## 3.3. Tests 

### 3.3.1 Unit Tests

Unit Tests are found within Master Data Rede and may be run with the command "npm test" or by selecting "Jest Tests" in the debug tab of VS code(the latter method enables debugging of the tests).

### 3.3.1.1 Controller Layer

In the controller layer tests were realized with full isolation from other layers with the usage of mocks from 'jest'.

It was tested:
- If a path was successfully created
- If an error coming from the database is correctly handled
- If an error coming from wrong input, and unknown references

The tests refered to are present in the file inside MasterDataRede in the repository in the following directory './MasterDataRede/src/Tests/Unitary_Tests/Path/controller/Path_ControllerTest.spec.ts'

### 3.3.1.2 Service Layer

In the service layer tests were realized with full isolation from other layers with the usage of mocks from 'jest'.

It was tested:
- If a Path was successfully created
- If an error coming from a domain object creation is correctly handled
- If an error coming from a node non-existence validation is correctly handled
- If an error coming from a line non-existence validation is correctly handled
- If an error coming from a path segments nodes non-existence validation is correctly handled

The tests refered to are present in the file inside MasterDataRede in the repository in the following directory './MasterDataRede/src/Tests/Unitary_Tests/Path/services/Path_CreateServiceTest.spec.ts'

### 3.3.1.2 Domain Layer

In the domain layer tests were realized with simple validation checks with the usage of 'jest'

It was tested:
-If a Path was successfully created with all the correct attributes
-If a Path failed to create with errors in PathKey
-If a Path failed to create with errors in LineCode

No more tested were needed, because everything else was checked in the service


The tests refered to are present in the file inside MasterDataRede in the repository in the following directory './MasterDataRede/src/Tests/Unitary_Tests/Path/domain/Path.spec.ts'

### 3.3.1.2 Repository Layer

In the repository layer tests were realized with full isolation from other layers with the usage of mocks from 'jest'.

It was tested:
- If functions from the repository layer called the dbdriver functions correctly

The tests refered to are present in the file inside MasterDataRede in the repository in the following directory './MasterDataRede/src/Tests/Unitary_Tests/Path/repository/PathRepositoryTest.spec.ts'

### 3.3.2 Integration Tests

### 3.3.2.1 Controller layer -> Service layer -> Domain layer

Full isolation from the repository layer was achieved with the usage of mocks from 'jest'.

It was tested:
- If a Path was able to be created successfully
- If a Path failed to create when the domain object would be invalid
- If a Path failed to create if a Line did not exist
- If a Path failed to create if a PathSegments Nodes did not exist

The tests refered to are present in the file inside MasterDataRede in the repository in the following directory './MasterDataRede/src/Tests/Integration_Tests/CreatePathTest.spec.ts'

### 3.3.2.1 System Tests

System tests were realized with the usage of postman.

It was tested:
- If a Path was successfully created when all attributes are valid
- If a Path failed to create if it already exists in the database
- If a Path failed to create with an error in it's attributes
- If a Path failed to create if a Line did not exist
- If a Path failed to create if a path segment Node did not exist

# 4. Implementation

## 4.1. Conformity with Design

### 4.1.1 At Application Level

Some of the design decisions made during the elaboration of the sequence diagram were not followed strictly due to them being flawed, resulting in a correction of the sequence diagram.

## 4.2 Relevant Commits

**Implementation**

[SP01][US:004][Implementation][refs issue #6][Started Implementation, added classes Path, PathSegment, Path_Schema, Controller, Service, Routes]

→ <<cset a5598bdeb096>>

[SP01][US:004][Implementation][refs issue #6][Added DTOs and mappers, fixed some paths and pathsegments problems]

→ <<cset b81c560b7b95>>

[SP01][US:004][Implementation][refs issue #6][Small changes, added Line, and PathType to Paths]

→ <<cset c4b66ac43172>>

[SP01][US:004][Implementation][refs issue #6]Implementation completed,]

→ <<cset f54328001ffd>>

[SP01][US:004][Implementation][refs issue #6][Added ValueObject in domain]

→ <<cset 82ebe0b0c872>>

[SP01][US:004][Implementation][refs issue #6][Added mapper to DTO2Domain]

→ <<cset 04f106921bc5>>

**Tests**

[SP01][US:004][Tests][refs issue #6][Added class CreatePathTest]

→ <<cset 9861c04384b3>>

[SP01][US:004][Tests][refs issue #6][Added classes Path_ControllerTests, Path_CreateServiceTests, Path_Tests]

→ <<cset 27bcf042f09a>>


# 5. Integration/Demonstration

-

# 6. Observations

-