# US4201 - Import xml file 
=======================================

# 1. Requirements

* As an Admin i want to import a xml file.




## Special Requirements



## List of Data and Technological Variations

-

# 2. Analysis

## Brief Format

The Data Administrator starts the file upload. The system requests the necessary data (a file exploxer windows opens and user selects file). Data Administrator inserts the requested data. The system shows the result of the request.



## SSD

![SSD_US4201.svg](docs/UserStories/US4201/SSD_US4201.svg)

## Complete Format

### Main Actor

* Data Administrator
## Interested Parts and their Interests

* Data Administrator: wants to be able to load a file with nodes, driver types, vehicle types, paths, lines, vehicle duties, driver duties, trips and workblocks.

## Pre-conditions

Must be a .xml file.

## Post-conditions

* The valid data on the file is registered in the system.

## Main Success Scenario (Basic Flux)

1. The Data Administrator starts the file upload.
2. The system requests the necessary data (a file exploxer windows opens and user selects file).
3. Data Administrator inserts the necessary data and submits.
4. The system shows the result of the request.


## Extensions (Alternative Fluxes)

 *a. User requests to cancel the operation.
 >		Use case ends.

 4a. Minimum mandatory data missing.
 >		1. System notifies the Data Administrator which data is missing.
 >		2. System allows the introduction of the missing data.
 >
 		> 2a. The user introduces the missing data. Use case continues.
 		> 2b. The user does not introduce the missing data. Use case ends.

 4b. Introduced data is invalid.
 >		1. System notifies the user.
 >		2. System allows the user to change the data.
 >
 		> 2a. The user changes the data. Use case continues.
 		> 2b. The user does not change the data. Use case ends.

  



# 3. Design

## 3.1. Functionality Realization
        
### 3.1.1 Structural Decisions
  
It was decided that SPA should upload the file to both MDV and MDR. It was also possible to upload it only to MDV and MDV would upload to MDR before trying to import the file.




### 3.1.2. Implementation Views

#### 3.1.2.1 Sequence Diagram

![SD_US4201.svg](docs/UserStories/US4201/SD_US4201.svg)

#### 3.1.2.2 Class Diagram

![CD_US4201.svg](docs/UserStories/US4201/CD_US4201.svg)

#### 3.1.2.2 Rest Diagram

![REST_US4201.svg](docs/UserStories/US4201/REST_US4201.svg)

## 3.2. Applied Patterns


- IOD : Inversion of Dependency is used as the service is injected into the component.
- DTO: Used to exchange data to the outside.
- Repository pattern.

## 3.3. Tests 

### 3.3.1 Unit Tests

Unit Tests are found within the same folder as the class it is testing

### 3.3.1.1 Controller Layer

In the controller layer tests were realized with full isolation from other layers with the usage of Jest spy

It was tested:

- should import file with success

- should fail importing file because no entity was registered

- should fail importing file because the file had invalid format.

- should fail importing file because the file was not existent.



### 3.3.1.2 Service Layer

In the service layer tests were realized with full isolation from other layers with the usage of Moq.

It was tested:


- should import file with success

- should fail importing file because no entity was registered

- should fail importing file because the file had invalid format.

- should fail importing file because the file was not existent.






### 3.3.2 Integration Tests

### 3.3.2.1 Controller layer -> Service layer 

Integration Tests are found within app->test folder

It was tested:

- should import file with success

- should fail importing file because no entity was registered

- should fail importing file because the file had invalid format.

- should fail importing file because the file was not existent.



### 3.3.2.1 System Tests

E2E test were made in protractor and are inside E2E folder

It was tested:


- should import file with success

- should fail importing file because no entity was registered

- should fail importing file because the file had invalid format.

- should fail importing file because the file was not existent.

# 4. Implementation

