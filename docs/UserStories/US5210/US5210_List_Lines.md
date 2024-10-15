# US5210 - List lines
=======================================

# 1. Requirements

* As a User I want to view the list of lines.

This requirement must allow the User to view and filter the list of lines.

## Special Requirements

-

## List of Data and Technological Variations

-

# 2. Analysis

## Brief Format

The User starts the viewing of the lines. The system shows the user the lines.

## SSD

![SSD_US5210.svg](SSD_US5210.svg)

## Complete Format

### Main Actor

* User

## Interested Parts and their Interests

* Data Administrator: wants to check if new data was inputted in the system.
* Manager: wants to check which lines exist in the system to be able to plan new data to input in the system.
* Client: wants to check which lines exist in the system that he may use. 

## Pre-conditions

-

## Post-conditions

-

## Main Success Scenario (Basic Flux)

1. User starts the viewing of the lines.
2. The system shows the user the lines.

## Extensions (Alternative Fluxes)

 *a. User requests to cancel the operation.
 >		Use case ends.

 3. User inputs filters for the lines.
 >		1. System shows new list of lines that fullfills the criteria.

## Frequency Of Ocurrence

-

## Open Questions

-

# 3. Design

## 3.1. Functionality Realization
        
### 3.1.1 Structural Decisions
  
-

### 3.1.2. Implementation Views

#### 3.1.2.1 Sequence Diagram

![SD_US5210.svg](SD_US5210.svg)

#### 3.1.2.2 Class Diagram

![CD_US5210.svg](CD_US5210.svg)

#### 3.1.2.3 Rest Resource

When obtaining the lines for the table.

![REST_US5210.svg](REST_US5210.svg)

## 3.2. Applied Patterns

- MVC : Each user story is organized into it's own corresponding Model, View and Controller. (Model is the object representation that holds the introduced values, View is the UI the user sees, Controller coordinates whathever happens in the view interactions),there is also a domain object that does a few local validations, a service is also used whenever http communication occurs.

## 3.3. Tests 

### 3.3.1 Unit Tests

Unit Tests are found within SPA and may be run with the command "npm t".

### 3.3.1.1 Controller Layer

In the controller layer tests were realized with full isolation from other layers with the usage of jasmine mocks

It was tested:
-If Lines were successfully listed
-If Lines were successfully listed (when there are no lines in the system)
-If an error from the request is correctly handled

The tests refered to are present in the .spec.ts file in the same folder as the .component.ts corresponding file

### 3.3.1.2 Service Layer

In the service layer tests were realized with full isolation from other layers with the usage of jasmine mocks

It was tested:
-If Lines were successfully obtained

The tests refered to are present in the .spec.ts file in the same folder as the .service.ts corresponding file

### 3.3.2 Integration Tests

### 3.3.2.1 Controller layer -> Service layer -> Domain layer

Full isolation from the MDR system was achieved with the usage of mocks from jasmine.

It was tested:
-If lines were listed
-If error from request is correctly handled

The tests refered to are present in the file inside SPA in the following directory './SPA/src/app/Tests/Integration_Tests/list-line.spec.ts'

### 3.3.2.1 E2E Tests

System tests were realized with the usage of protractor, they can be run with the command 'ng e2e' and the other systems must be running locally for the tests to run correctly.

It was tested:
-If every line is listed
-If the filters are working correctly

# 4. Implementation

## 4.1. Conformity with Design

### 4.1.1 At Application Level

The design decisions were strictly followed resulting in a well structured MVC architecture.

## 4.2 Relevant Commits

**Implementation**
[SP04][US:5210][Implementation][refs issue #103 ] [Added listings component. Started creating the line listing component.]

→ <<cset b7570dd16e2f>>

[SP04][US:5210][Implementation][refs issue #103 ] [Added connection to MDR, lines are now obtained from the db. Added multiple parameter searches to the table.]

→ <<cset c2550aca97eb>>

**Tests**
[SP04][US:5210][Testing][refs issue #103 ] [Added unit tests, integration tests and e2e tests and fixed detected bugs.]

→ <<cset a22592bbcb2e>>

# 5. Integration/Demonstration

-

# 6. Observations

-