# US5102 - Login a user
=======================================

# 1. Requirements

* As a User i want to be able to login in the system

This requirement must allow the User to login in the system by specifying his name, email, date of birth, address and password.



## Special Requirements

-

## List of Data and Technological Variations

-

# 2. Analysis

## Brief Format

The User starts the login process. The system requests the necessary data (ex.,  email, password ). User inserts the requested data. The system shows the user the introduced data, asking to confirm. The User confirms. The system logs in the user and notifies the user of the success of the operation.



## SSD

![LoginUserSSD.svg](LoginUserSSD.svg)

## Complete Format

### Main Actor

* User
## Interested Parts and their Interests

* User: wants to login in the system so he have access to system functionalities

## Pre-conditions



## Post-conditions

* The user is logged in the system

## Main Success Scenario (Basic Flux)

1. User starts the login process.
2. The system requests the necessary data.
3. User inserts the necessary data.
4. The system validates the introduced data and asks for confirmation.
5. The User confirms.
6. The logs in  the user and notifies the user of the operation success.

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

 5a. The system detects the introduced unique code (email) already exists in the databse.
 >		1. System notifies the user with a specific mesasge and HTTP code.
 >		2. System allows the user to change the data (step 3).
  >
 		> 2a. The user changes the data. Use case continues.
 		> 2b. The user does not change the data. Use case ends.		 

## Frequency Of Ocurrence

-

## Open Questions

-

# 3. Design

## 3.1. Functionality Realization
        
### 3.1.1 Structural Decisions
  
In order for the user to stay logged, it was used the locastorage to save a model of the current logged user ( including the jwtoken).




### 3.1.2. Implementation Views

#### 3.1.2.1 Sequence Diagram

![LoginUserSD.svg](LoginUserSD.svg)

#### 3.1.2.2 Class Diagram

![LoginUserCD.svg](LoginUserCD.svg)

## 3.2. Applied Patterns


- IOD : Inversion of Dependency is used as the service is injected into the component.
- DTO: Used to transfer data between the system and with back-end (MDV)

## 3.3. Tests 

### 3.3.1 Unit Tests

Unit Tests are found within the same folder as the class it is testing

### 3.3.1.1 Component Layer

In the controller layer tests were realized with full isolation from other layers with the usage of Jest spy

It was tested:
-If a user  successfully logs in

-If an error coming from the server is correctly handled

-If an error coming from a local validation is correctly handled



### 3.3.1.2 Service Layer

In the service layer tests were realized with full isolation from other layers with the usage of Jest spy

It was tested:


-If a user was successfully created

-If an error coming from the server is correctly handled

-If an error coming from a local validation is correctly handled



### 3.3.1.2 Model Layer



It was tested:

-If a login user model was successfully created with all the correct attributes.




-If a user failed to create with invalid in email.

-If a user failed to create with invalid in password.



### 3.3.2 Integration Tests

### 3.3.2.1 Controller layer -> Service layer -> Model layer

Integration Tests are found within app->test folder

It was tested:

-If a user sucessfully logs in.

-If a user failed to login due to validations.

-If a user failed to login due to server error response.



### 3.3.2.1 E2E Tests

E2E test were made in protractor and are inside E2E folder

It was tested:


-If a user sucessfully logs in.

-If a user failed to login due to failed validations.

-If a user failed to login due to server error response.

# 4. Implementation



## 4.1 Relevant Commits


Rogério Alves (1171250)
[SP03][US:5102[Implementation][refs issue #53 ] [ Login system implemented in SPA]

→ <<cset d43c8dd21a12>>

Edit Pin to top Mark as spam Delete 4 days ago
Rogério Alves (1171250)
[SP03][US:5102[Implementation][refs issue #53 ] [ Changed e2e tests to take into account that theres must be a user loged in ( made it using the browser local storage)]

→ <<cset 5c367c80647f>>

Edit Pin to top Mark as spam Delete 4 days ago
Rogério Alves (1171250)
[SP03][US:5102[Implementation][refs issue #53 ] [ improved the login fucntionality, display the name of the current logged user on the main navbar ]

→ <<cset b35f32f07d64>>

Edit Pin to top Mark as spam Delete 3 days ago
Rogério Alves (1171250)
[SP03][US:5102[Implementation][refs issue #53 ] [removed console logs ]

→ <<cset 2b4fa745cf79>>

Edit Pin to top Mark as spam Delete 3 days ago
Rogério Alves (1171250)
[SP03][US:5102[Implementation][refs issue #53 ] [ added authorization and authentication in MDR so the user using MDR services must first login in the system (MDV) nad have a jwtoken ]

→ <<cset 0775d44e9fab>>

Edit Pin to top Mark as spam Delete 3 days ago
Rogério Alves (1171250)
[SP03][US:5102[Implementation][refs issue #53 ] [ fixed a bug in spa when the role was in upper or lower case ]

→ <<cset c442d43df378>>

Edit Pin to top Mark as spam Delete 3 days ago
Rogério Alves (1171250)
[SP03][US:5102[Implementation][refs issue #53 ] [ added http interceptor in spa for all requests made to API's minus the login request which should not have an auth header]

→ <<cset f9129ba99ea2>>



Edit Pin to top Mark as spam Delete 2 days ago
Rogério Alves (1171250)
[SP03][US:5102][Tests][refs issue #53 ] [ unit, integration and E2E tests for login and register user in SPA]

→ <<cset 379b8a2ee6b0>>













