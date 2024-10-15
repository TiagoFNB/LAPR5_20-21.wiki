# US5102 - List nodes
=======================================

# 1. Requirements

* As a User, Manager or Admin i want to be able to list nodes in the system

This requirement must allow the User, Manager and Admin to list all nodes.



## Special Requirements

-

## List of Data and Technological Variations

-

# 2. Analysis

## Brief Format

The User starts the process to list all nodes . The system shows the requested information. The User select a filter method. The system shows the filtered information.



## SSD

![SSD_US5209.svg](docs/UserStories/US5209/SSD_US5209.svg)

## Complete Format

### Main Actor

* User, Manager , Admin
## Interested Parts and their Interests

* User: wants to be able to see the list of nodes from  he can travel.
* Admin: wants to be able to see the list of nodes so he can manage them.
* Manager: wants to be able to see the list of nodes so he can manage them.

## Pre-conditions



## Post-conditions

* There must be nodes registered in the system

## Main Success Scenario (Basic Flux)

1. User starts the  process to list all nodes.
2. The system shows the list of nodes.


## Extensions (Alternative Fluxes)

 *a. User requests to cancel the operation.
 >		Use case ends.


## Frequency Of Ocurrence

-

## Open Questions

-

# 3. Design

## 3.1. Functionality Realization
        
### 3.1.1 Structural Decisions
  
In order for the user, manager or admin to be able to use this information we have decided to implement 4 kinds of differemt filters.




### 3.1.2. Implementation Views

#### 3.1.2.1 Sequence Diagram

![SD_US5209.svg](docs/UserStories/US5209/SD_US5209.svg)

#### 3.1.2.2 Class Diagram

![CD_US5209.svg](docs/UserStories/US5209/CD_US5209.svg)

## 3.2. Applied Patterns


- IOD : Inversion of Dependency is used as the service is injected into the component.


## 3.3. Tests 

### 3.3.1 Unit Tests

Unit Tests are found within the same folder as the class it is testing

### 3.3.1.1 Component Layer

In the controller layer tests were realized with full isolation from other layers with the usage of Jest spy

It was tested:
-If component was created

-If node list contains 2 nodes

-If node list contains 0 nodes

-If service error is handled





### 3.3.1.2 Service Layer

In the service layer tests were realized with full isolation from other layers with the usage of Jest spy

It was tested:


-If it was able to import nodes

-If an error coming from the server is correctly handled







### 3.3.2 Integration Tests

### 3.3.2.1 Controller layer -> Service layer -> Model layer

Integration Tests are found within app->test folder

It was tested:

-If it was able to import nodes

-If an error coming from the server is correctly handled



### 3.3.2.1 E2E Tests

E2E test were made in protractor and are inside E2E folder

It was tested:


-If a user can sucessfully see the list of nodes 

-If a user can sucessfully apply one of the filters implemented.

# 4. Implementation


