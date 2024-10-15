# US4010 - Delete a user account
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
The system deletes the user account.



## SSD

![SSD_US4010.svg](docs/UserStories/US4010/SSD_US4010.svg)

## Complete Format

### Main Actor

* User
## Interested Parts and their Interests

* User: wants to be able to exercise the right specified in RGPD and delete his account and all his sensitive information from the system. 

## Pre-conditions

User must have an account.


## Post-conditions

* The user account is deleted from the system.

## Main Success Scenario (Basic Flux)

1. The User starts the process to delete his account.
2. The system request the necessary data(email and password).
3. The User inserts and confirm. 
4. The system deletes the user account and inform the sucess of operation.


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
  
In order to make this irreversible operation very secure, we implemented 2 validations alot of validation:

-The email specified by the user must belong to the same account he his logged into, this is done by comparing the specified email with the email provided in the authorization token, so the user cannot guess and delete other accounts.

-The email and password must be provided by the user and have to be right, so if the user leaves his account logged in, in someone else computer, his account is safe from being deleted.



### 3.1.2. Implementation Views

#### 3.1.2.1 Sequence Diagram

![SD_US4010.svg](docs/UserStories/US4010/SD_US4010.svg)

#### 3.1.2.2 Class Diagram

![CD_US4010.svg](docs/UserStories/US4010/CD_US4010.svg)

#### 3.1.2.3 Rest Diagram

![REST_US4201.svg](docs/UserStories/US4010/REST_US4010.svg)

## 3.2. Applied Patterns


- IOD : Inversion of Dependency is used as the service is injected into the component.
- DTO : We use dto to exchange information from and to outside.
- Repository pattern : There is a generic repository

## 3.3. Tests 

### 3.3.1 Unit Tests



### 3.3.1.1 Controller layer

In the controller layer tests were realized with full isolation from other layers with the usage of Jest spy

It was tested:

-if a user is able to delete his account

-if an error from service is handled

-if the authorization token  dont match the email provided, the user must fail to delete the account



### 3.3.1.2 Service Layer

In the service layer tests were realized with full isolation from other layers.

It was tested:


-if a user is able to delete his account.

-if an error from database is handled.

-if, when the the password dont match the account of the user, the user is not able to delete his account.





### 3.3.2 Integration Tests

### 3.3.2.1 Controller layer -> Service layer 

Integration Tests are found within app->test folder

It was tested:

-if a user is able to delete his account.

-if an error from database is handled.

-if the authorization token  dont match the email provided, the user must fail to delete the account

-if, when the the password dont match the account of the user, the user is not able to delete his account.



### 3.3.2.1 System Tests

E2E test were made in protractor and are inside E2E folder

It was tested:


-if a user is able to delete his account.

-if the authorization token  dont match the email provided, the user must fail to delete the account

-if, when the the password dont match the account of the user, the user is not able to delete his account.

# 4. Implementation

