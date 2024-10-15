# US0001 - File Upload
=======================================

# 1. Requirements

* As a Data Administrator i want to ve able to load nodes, driver types, vehicle types, paths and lines.

This requirement must allow the Data Administrator to upload a file with data that will be loaded into the DB.
## Special Requirements

-

## List of Data and Technological Variations

-

# 2. Analysis

## Brief Format

The Data Administrator starts the file upload. The system requests the necessary data (a file exploxer windows opens and user selects file). Data Administrator inserts the requested data. The system shows the result of the request. 


## SSD

![SSD_US001.svg](docs/UserStories/US0001/SSD_US001.svg)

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
3. Data Administrator inserts the necessary data and sends request.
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
 >		1. System sends a bad request response saying file is invalid.

# 3. Design

## 3.1. Functionality Realization
        
### 3.1.1 Structural Decisions
  
- Followed the bulletproof folder structure, for this use case there is the following folder: Controller, Services, Routes.

### 3.1.2. Implementation Views

#### 3.1.2.1 Sequence Diagram

![SD_US001.svg](docs/UserStories/US0001/SD_US001.svg)

#### 3.1.2.2 Class Diagram

![CD_US001.svg](docs/UserStories/US0001/CD_US001.svg)

## 3.1.2.3. Rest Resource

![REST_US001.svg](docs/UserStories/US0001/REST_US001.svg)



## 3.2. Applied Patterns

- The Onion Architectural Pattern was followed which implies the use of:
	* Responsability Separation
	* Inversion of dependencies
- Loaders
- Repository Pattern

## 3.3. Tests 

- For this Use Case there are only unitary tests, since the file upload envolves many complicated variables that implementing unitary tests would take to much time and consequently the use case could be not finished in time



### 3.3.2.1 System Tests

System tests were realized with the usage of postman.

It was tested:

-If the loading of Driver Types worked.

-If the loading of Vehicle Types worked.

-If the loading of Nodes,Paths and Lines worked.

-If the loading of Driver Types failed.

-If the loading of Vehicle Types failed.

-If the loading of Nodes,Paths and Lines failed.

-If the file uploaded was not an xml/glx file.

# 4. Implementation

## 4.1. Conformity with Design

### 4.1.1 At Application Level

Some of the design decisions made during the elaboration of the sequence diagram were not followed strictly due to them being flawed, resulting in a correction of the sequence diagram.

# 6. Observations

-