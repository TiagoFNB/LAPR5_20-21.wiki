# US5007 - Login a new user
=======================================

# 1. Requirements

* As a User i want to be able to login in the system

This requirement must allow the User to login in the system by specifying his email and password.



## Special Requirements

-

## List of Data and Technological Variations

-

# 2. Analysis

## Brief Format

The User starts the login process. The system requests the necessary data (ex., email and password ). User inserts the requested data. The system shows the user the introduced data, asking to confirm. The User confirms. The system logs in the user and notifies of the success of the operation.



## SSD

![LoginUserSSD.svg](LoginUserSSD.svg)

## Complete Format

### Main Actor

* User
## Interested Parts and their Interests

* User: wants to login in the system so he have access to system functionalities.

## Pre-conditions



## Post-conditions

* The user is logged in the system

## Main Success Scenario (Basic Flux)

1. User starts the login process.
2. The system requests the necessary data.
3. User inserts the necessary data.
4. The system validates the introduced data and asks for confirmation.
5. The User confirms.
6. The system logs in the user and notifies the user of the operation success.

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

 5a. The system detects the introduced unique code (email) or the password dont match the email.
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
  
In order to provide a safe and reliable way for the user to stay logged in the system we used JwTokens that are sent in the body of the response of a successfully login request.




### 3.1.2. Implementation Views

#### 3.1.2.1 Sequence Diagram

![LoginUserSD.svg](LoginUserSD.svg)

#### 3.1.2.2 Class Diagram

![LoginUserCD.svg](LoginUserCD.svg)

## 3.2. Applied Patterns


- IOD : Inversion of Dependency is used as the service is injected into the component.
- Onion Acrchitecure  : Pure domain classes and full onion achitecture was implemented where each layer only depends on layers above them.
- Repository Patrtern: A repository for each Aggregate root was implemented and a generic Base Repository.
- DTO: DTO's were used to transfer, manipulate and decouple data in the system.

## 3.3. Tests 

### 3.3.1 Unit Tests

Unit Tests are found within xUnitTestMDV project inside same solution in the UserTest->UnitTest folder

### 3.3.1.1 Controller Layer

In the controller layer tests were realized with full isolation from other layers with the usage of moq

It was tested:
-If a user could successfully log in.

-If an error coming from the database ( invalid account) is correctly handled.





### 3.3.1.2 Service Layer

In the service layer tests were realized with full isolation from other layers with the usage of moq

It was tested:


-If a user was successfully logged in

-If an error coming from the database ( invalid account) is correctly handled.



### 3.3.1.2 Domain Layer

No tests were perfomed in domain layer sicne this use case dont use the User domain class. It only verifies if the provided Email and password match a user registered in the system.




### 3.3.2 Integration Tests

### 3.3.2.1 Controller layer -> Service layer 

Unit Tests are found within xUnitTestMDV project inside same solution in the UserTest->IntegrationTest folder

It was tested:
-If a user could successfully log in.

-If an error coming from the database ( invalid account) is correctly handled.



### 3.3.2.1 System Tests

System tests were realized with the usage of postman.

It was tested:
-If a user with a valid email and password could successfully log in.

-If a user with a  email and / or password  that did not match any user in the system could not successfully log in.

# 4. Implementation



## 4.1 Relevant Commits



Edit Pin to top Mark as spam Delete 2020-12-14
Rogério Alves (1171250)
[SP03][US:4107[Implementation][refs issue #79 ] [Login system and Jwt toekns fully implemented to use role based authorization on api services]

→ <<cset ba32dde5ac1a>>




Edit Pin to top Mark as spam Delete 4 days ago
Rogério Alves (1171250)
[SP03][US:4107[Implementation][refs issue #79 ] [Changed the route from /api/ to /mdvapi/ so theres a clear distinction between this api and MDR api]

→ <<cset b26c38ba9cb3>>

Edit Pin to top Mark as spam Delete 4 days ago
Rogério Alves (1171250)
[SP03][US:4107[Implementation][refs issue #79 ] [changed the response to login request to now send a dto with more information then just jwtoken]

→ <<cset 7198113e8048>>



Edit Pin to top Mark as spam Delete 2 days ago
Rogério Alves (1171250)
[SP03][US:4107][Tests][refs issue #79 ] [Integration tests for login user ]

→ <<cset 483f47dbd014>>

Edit Pin to top Mark as spam Delete yesterday
Rogério Alves (1171250)
[SP03][US:4107][Tests][refs issue #79 ] [System tests for register/login users]

→ <<cset f043a9a25111>>