# US5007 - Create a new Node
=======================================

# 1. Requirements

* As a Data Administrator i want to create a new node.

This requirement must allow the Data Administrator to create a new node by declaring it's name (ex., "node1"), short name (ex., “nd1”) , latitude and longitude , if the node is depot or relief point and the crew travel time duration and its reference node.

It refers and is closely intimate to [0002](./US0002/US0002_Create_Node.md), US0002 acts as the backend while US5005 acts as the UI.

## Special Requirements

-

## List of Data and Technological Variations

-

# 2. Analysis

## Brief Format

The Data Administrator starts the creation of a new node. The system requests the necessary data (ex., short name ,name,coordinates, node type and crew travel time information). Data Administrator inserts the requested data. The system shows the user the introduced data, asking to confirm. The Data Administrator confirms. The system creates a new node and notifies the user of the success of the operation.


## SSD

![US5005SSD.svg](US5005SSD.svg)

## Complete Format

### Main Actor

* Data Administrator

## Interested Parts and their Interests

* Data Administrator: wants to create a new node so it is available in the system.
* User: wants to use that information to decide on where to travel.

## Pre-conditions

- If a crew travel time node is specified it must already exists in the system.

## Post-conditions

* The node is created.

## Main Success Scenario (Basic Flux)

1. Data Administrator starts the creation of a new node.
2. The system requests the necessary data.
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
 >		1. System notifies the Data Administrator.
 >		2. System allows the Data Administrator to change the data (step 3).
  >
 		> 2a. The Data Administrator changes the data. Use case continues.
 		> 2b. The Data Administrator does not change the data. Use case ends.
 6a. The system detects the introduced crew travel time reference node dont exists.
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
  
-Even though the identifier of node is short name we opted to suggest the name of nodes for the user when selecting the crew travel time reference node becouse it is more clean to show the name instead of the short name.

- We decided that for each key press the user does inside the crew travel time reference node form input, the system request the api a new list of nodes filtered by thoose keys tahat the user pressed, instead of retrieving a full list of nodes when the component is loaded. This makes the system requests much more time the service of get nodes of the api but this requests are much lighter then asking for a full list of node and also the memory that the spa takes is much lower.

### 3.1.2. Implementation Views

#### 3.1.2.1 Sequence Diagram

![US5005SD.svg](US5005SD.svg)

#### 3.1.2.2 Class Diagram

![US5005CD.svg](US5005CD.svg)

## 3.2. Applied Patterns

- MVC : Each user story is organized into it's own corresponding Model, View and Controller. (Model is the object representation, i.e: Node, View is the UI the user sees, Controller coordinates whathever happens in the view interactions), a service is also used whenever http communication occurs.
-IOD : Inversion of Dependency is used as the service is injected into the component.

## 3.3. Tests 

### 3.3.1 Unit Tests

Unit Tests are found within SPA and may be run with the command "npm t".

### 3.3.1.1 Controller Layer

In the controller layer tests were realized with full isolation from other layers with the usage of jasmine mocks

It was tested:
-If a Node was successfully created
-If an error coming from the database is correctly handled
-If an error coming from a local validation is correctly handled

The tests refered to are present in the .spec.ts file in the same folder as the .component.ts corresponding file

### 3.3.1.2 Service Layer

In the service layer tests were realized with full isolation from other layers with the usage of jasmine mocks

It was tested:
-If a Node was successfully created
-If an error coming from a domain object creation is correctly handled
-If an error coming from MDR is correctly handled

The tests refered to are present in the .spec.ts file in the same folder as the .service.ts corresponding file

### 3.3.1.2 Model Layer

In the domain layer tests were realized with simple validation checks with the usage of jasmine mocks

It was tested:
-If a node was successfully created with all the correct attributes
-If a node was successfully created with only the required fields
-If a node failed to create with missing required attributes
-If a node failed to create due to local validtation errors


The tests refered to are present in the .spec.ts file in the same folder as the .ts corresponding file

### 3.3.2 Integration Tests

### 3.3.2.1 Controller layer -> Service layer -> Domain layer

Full isolation from the MDR system was achieved with the usage of mocks from jasmine.

It was tested:
-If a node was able to be created successfully
-If a node failed to create when the domain object would be invalid
-If a node failed to create if a  crew travel time reference node did not exist


The tests refered to are present in the file inside SPA in the following directory './SPA/src/app/Tests/Integration_Tests/register-line.spec.ts'

### 3.3.2.1 E2E Tests

System tests were realized with the usage of postman.

It was tested:
-If a node was successfully created when all attributes are valid
-If a node failed to create if it already exists in the database
-If a node failed to create with an error in it's attributes
-If a node failed to create if a crew travel time reference node did not exist
-If a node failed to create if not all of the necessary attributes in the form were filled

# 4. Implementation

## 4.1. Conformity with Design

### 4.1.1 At Application Level

The design decisions were strictly followed resulting in a well structured MVC architecture.

## 4.2 Relevant Commits


SP01][US:5005][Project Structure][refs issue #30] [Changed the component name of register nodes]

→ <<cset 9bf319bd06ea>>


[SP01][US:5005][Project Structure][refs issue #30] [ established html for Node registration and Node model. Also implemented an auto complete search box for when user wants to specify a reference node for the cew travel time, improved some things on the overall project like using routerLinkActive on menus ]

→ <<cset 421041662c74>>


[SP02][US:5005][Project Structure][refs issue #30] [ implemented a way to clear the fields of node registration forms when success happens on registering it ]

→ <<cset 912ed0daa2c0>>


[SP02][US:5005][Project Structure][refs issue #30] [ improved way to reset forms when registering a node with success, implemented the http post request to the MDR for registering a node ]

→ <<cset 66bdaa540783>>


[SP02][US:5005][Project Structure][refs issue #30] [added proxys to avoid CORS error and having to install a chrome thrid party plugin to bypass it ]

→ <<cset 42ec9999f9ef>>


[SP02][US:5005][Project Structure][refs issue #30] [changed line services to reflect last changes (proxys) ]

→ <<cset 4a4501933363>>


[SP02][US:5005][Project Structure][refs issue #30] [Fixed a bug that ,when registering a node after the previously registered node had a crew travel time reference node, caused an error even if all validations passed ]

→ <<cset c564c97ee203>>


[SP02][US:5005][Project Structure][refs issue #30] [ Added functionality to retrieve all node short names so it can be suggested when registering a new node in the field of specifing a reference node for the crew travel time]

→ <<cset 1e282a0c4716>>


[SP02][US:5005][Tests][refs issue #30] [ unit tests for register node component, node service and node model ]

→ <<cset 6ba05d5cde0f>>


[SP02][US:5005][Implementation][refs issue #30] [ fixed error message when error comes from not finding the backend ]

→ <<cset c415be2d8301>>


[SP02][US:5005][Implementation][refs issue #30] [ omited types of Depot and reliefPoint in constructor of node so it becomes more flexible ('can be passed as tring or boolean), although it was not required for now]

→ <<cset bbc9532176f0>>


[SP02][US:5005][Tests ][refs issue #30] [ Integration Tests done]

→ <<cset 89d33284411a>>

[SP02][US:5005][Tests ][refs issue #30] [ E2E Tests not yet done ]

→ <<cset 69a800745477>>


[SP02][US:5005][Tests ][refs issue #30] [ some E2E Tests done for node registration ]

→ <<cset bda387d0a62d>>


[SP02][US:5005][Tests ][refs issue #30] [ some more E2E Tests done for node registration ]

→ <<cset d3450cee7efd>>


[SP02][US:5005][Tests ][refs issue #30] [ fixed e2e tests ]

→ <<cset 8bd09bf88b85>>


[SP02][US:5005][Tests ][refs issue #30] [ increased the wait time of e2e tests ]

→ <<cset 598138a148a1>>


[SP02][US:5005][Implementation][refs issue #30] [ improved error handling ]

→ <<cset caf401457074>>


[SP02][US:5005][Implementation][refs issue #30] [changed some methods names that were wrong ]

→ <<cset 6764b230e63d>>


SP02][US:5005][BUG ][refs issue #30] [ fixed a bug that caused an error in chrome console when in an autocomplete field inside registrations components a user deleted the name and the software tried to search for undefined node on keyup event ]

→ <<cset ae299f0007fa>>


[SP02][US:5005][Test ][refs issue #30] [ Tests for planing visualization]

→ <<cset cf0828ff8423>>


[SP02][US:5005][Test ][refs issue #30] [ More Tests for planing visualization]

→ <<cset 2b7e7bc05daf>>


[SP02][US:5005][Implementation][refs issue #30] [fixed a bug in local node validation, fixed tests acordingly, added proxy file and script to use the MDR that is on heroku ]

→ <<cset 5bb569973bd5>>





# 5. Integration/Demonstration

-

# 6. Observations

-