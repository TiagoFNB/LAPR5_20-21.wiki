# US5202 - Delete a user
=======================================

# 1. Requirements

* As a User i want to be able to delete my account.

This use case must allow the User to delete his account ( all his sensitive information) from the system.





## Special Requirements



## List of Data and Technological Variations

-

# 2. Analysis

## Brief Format

The User starts the process to delete his account. The system request the necessary data(email and password). The User inserts and confirm. 
The system deletes the user account and inform the sucess of operation, logging out the user after some seconds.



## SSD

![SSD_US5202.svg](docs/UserStories/US5202/SSD_US5202.svg)

## Complete Format

### Main Actor

* User
## Interested Parts and their Interests

* User: wants to be able to exercise the right specified in RGPD and delete his account and all his sensitive information from the system. 

## Pre-conditions

Useer must be logged in the system.

## Post-conditions

* The user account is deleted from the system and the user gets logged out from the system in some seconds.

## Main Success Scenario (Basic Flux)

1. The User starts the process to delete his account.
2. The system request the necessary data(email and password).
3. The User inserts and confirm. 
4. The system deletes the user account and inform the sucess of operation, logging out the user after some seconds.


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
  
In order to make this irreversible operation very secure, all the validations are performed in the backend.
The only validation done in SPA is if the email have the correct format to save some processing time in MDV.



### 3.1.2. Implementation Views

#### 3.1.2.1 Sequence Diagram

![SD_US5202.svg](docs/UserStories/US5202/SD_US5202.svg)

#### 3.1.2.2 Class Diagram

![CD_US5202.svg](docs/UserStories/US5202/CD_US5202.svg)

## 3.2. Applied Patterns


- IOD : Inversion of Dependency is used as the service is injected into the component.

## 3.3. Tests 

### 3.3.1 Unit Tests

Unit Tests are found within the same folder as the class it is testing

### 3.3.1.1 Component Layer

In the controller layer tests were realized with full isolation from other layers with the usage of Jest spy

It was tested:

-component should be created with success.

-User is able to delete his account

-Error from service is correctly handled

-Error from local validation is correctly handled


### 3.3.1.2 Service Layer

In the service layer tests were realized with full isolation from other layers with the usage of Jest spy

It was tested:


-component should be created with success.

-User is able to delete his account

-Error from service is correctly handled





### 3.3.2 Integration Tests

### 3.3.2.1 Controller layer -> Service layer 

Integration Tests are found within app->test folder

It was tested:

-component should be created with success.

-User is able to delete his account

-Error from service is correctly handled

-Error from local validation is correctly handled



### 3.3.2.1 E2E Tests

E2E test were made in protractor and are inside E2E folder

It was tested:


-User is able to delete his account

-Error, becouse the email address is not the from the User is corectly handled.

-Error, becouse the password specified is wrong.

-Error from local validation is correctly handled

# 4. Implementation


