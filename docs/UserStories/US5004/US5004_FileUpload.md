# US5004 - File Upload
=======================================

# 1. Requirements

* As a Data Administrator i want to ve able to load nodes, driver types, vehicle types, paths and lines.

This requirement must allow the Data Administrator to upload a file with data that will be loaded into the DB.
It refers and is closely intimate to [0001](./US0001/US0001_FileUpload.md), US0001 acts as the backend while US5004 acts as the UI.
## Special Requirements

-

## List of Data and Technological Variations

-

# 2. Analysis

## Brief Format

The Data Administrator starts the file upload. The system requests the necessary data (a file exploxer windows opens and user selects file). Data Administrator inserts the requested data. The system shows the result of the request. 


## SSD

![SSD_US5004.svg](SSD_US5004.svg)

## Complete Format

### Main Actor

* Data Administrator

## Interested Parts and their Interests

* Data Administrator: wants to be able to load a file with nodes, driver types, vehicle types, paths and lines.

## Pre-conditions

* Must be a xml or glx file.

## Post-conditions

* The valid data is stored in the database.

## Main Success Scenario (Basic Flux)

1. The Data Administrator starts the file upload.
2. The system requests the necessary data (a file exploxer windows opens and user selects file).
3. Data Administrator inserts the necessary data and submits.
4. The system shows the result of the request.


## Extensions (Alternative Fluxes)

 *a. Data Administrator requests to cancel the operation.
 >		Use case ends.

 4a. Minimum mandatory data in a object missing.
 >		1. System continues to load the rest of the file but stores the error in a array that is showed in response.

 4b. Introduced data is invalid.
 >		1. System continues to load the rest of the file but stores the error in a array that is showed in response.
 
 4c. The system detects the introduced unique code already exists in the databse.
 >		1. System continues to load the rest of the file but stores the error in a array that is showed in response.
 
 4d. The file inserted is not valid ( not an xml or glx file).
 >		1. System does not allow the user to submit and allows to insert another file.

# 3. Design

## 3.1. Functionality Realization
        
### 3.1.1 Structural Decisions
  
- All the services are located inside services folder which is inside core folder.
- All the components have their specific folder inside the app folder

### 3.1.2. Implementation Views

#### 3.1.2.1 Sequence Diagram

![SD_US5004.svg](SD_US5004.svg)

#### 3.1.2.2 Class Diagram

![CD_US5004.svg](CD_US5004.svg)


## 3.2. Applied Patterns

- MVC : Each user story is organized into it's own corresponding Model, View and Controller. (Model is the object representation, i.e: Node, View is the UI the user sees, Controller coordinates whathever happens in the view interactions), a service is also used whenever http communication occurs.
## 3.3. Tests 

### 3.3.1 Unit Tests

- Unit Tests are found within SPA and may be run with the command "npm t".

### 3.3.1.1 Controller Layer

Tests made:

-'it should create'

-'it should receive response with message'

-'it should receive response with message, second case (error array has items)'

### 3.3.1.2 Services Layer

Tests made:

-'should be created'

-'Should get response  using http request'

-'should return an error when the server returns a 404'

### 3.3.2 Integration Tests

Tests made:

-'should create'

-'should receive response with message'

-'should receive response with message, second case (error array has items)'

-'should receive response with message, second case (error from server)'


### 3.3.2.1 E2E Tests

System tests were realized with the usage of postman.

It was tested if:

-user was allowed and file was uploaded 

-user was not allowed to upload file

-user was allowed and file was uploaded, but there were erros logged


# 4. Implementation

## 4.1. Conformity with Design

### 4.1.1 At Application Level

Some of the design decisions made during the elaboration of the sequence diagram were not followed strictly due to them being flawed, resulting in a correction of the sequence diagram.

## 4.2 Relevant Commits

**Implementation**
[SP02] [US:5004] [Implementation] [ refs issue #29 ] [ Added component,service and template for this use case ]

→ <<cset 340cb56af603>>

[SP02] [US:5004] [Implementation] [ refs issue #29 ] [ Fixed minor errors ]

→ <<cset 38443243ee6a>>

[SP02] [US:5004] [Testing] [ refs issue #29 ] [ Added Unit, Integration and E2E Tests for this use case ]

→ <<cset 068868194092>>



# 6. Observations

-