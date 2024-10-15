# US5201 - Import a xml file
=======================================

# 1. Requirements

* As a Admin i want to import a file.





## Special Requirements

- Both MDV and MDR components must be active while importing a file for a sucessfully operation

## List of Data and Technological Variations

-

# 2. Analysis

## Brief Format

The Data Administrator starts the file upload. The system requests the necessary data (a file exploxer windows opens and user selects file). Data Administrator inserts the requested data. The system shows the result of the request.



## SSD

![SSD_US5201.svg](docs/UserStories/US5201/SSD_US5201.svg)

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
  
In order to upload the file to both MDR and MDV we decided to make the SPA responsible to send it for both instead of sending first to one of them 
and then that one send to the other.




### 3.1.2. Implementation Views

#### 3.1.2.1 Sequence Diagram

![SD_US5201.svg](docs/UserStories/US5201/SD_US5201.svg)

#### 3.1.2.2 Class Diagram

![CD_US5201.svg](docs/UserStories/US5201/CD_US5201.svg)

## 3.2. Applied Patterns


- IOD : Inversion of Dependency is used as the service is injected into the component.

## 3.3. Tests 

### 3.3.1 Unit Tests

Unit Tests are found within the same folder as the class it is testing

### 3.3.1.1 Component Layer

In the controller layer tests were realized with full isolation from other layers with the usage of Jest spy

It was tested:

-'it should import with sucess'

-'it should receive response with message'

-'it should receive response with message, second case (error array has items)'



### 3.3.1.2 Service Layer

In the service layer tests were realized with full isolation from other layers with the usage of Jest spy

It was tested:


-Should be imported sucessfully

-'Should get response using http request'

-'should return an error when the server returns a 404'






### 3.3.2 Integration Tests

### 3.3.2.1 Controller layer -> Service layer 

Integration Tests are found within app->test folder

It was tested:

-'should be imported'

-'should receive response with message'

-'should receive response with message, second case (error array has items)'

-'should receive response with message, second case (error from server)'



### 3.3.2.1 E2E Tests

E2E test were made in protractor and are inside E2E folder

It was tested:


-user was not allowed to upload file becouse it was invalid


-user was not allowed to upload file becouse it was null

-user was allowed and file was uploaded, but there were erros logged

# 4. Implementation
