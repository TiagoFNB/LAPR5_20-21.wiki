# US5102 - Register a new user
=======================================

# 1. Requirements

* As a User i want to be able to register in the system

This requirement must allow the User to register in the system by specifying his name, email, date of birth, address and password.



## Special Requirements

-

## List of Data and Technological Variations

-

# 2. Analysis

## Brief Format

The User starts the tregistration process. The system requests the necessary data (ex., name, email, date of birth, address and password ). User inserts the requested data. The system shows the user the introduced data, asking to confirm. The User confirms. The system register the user and notifies the user of the success of the operation.



## SSD

![UserRegistrationSSD.svg](UserRegistrationSSD.svg)

## Complete Format

### Main Actor

* User
## Interested Parts and their Interests

* User: wants to register in the system so he have access to system functionalities

## Pre-conditions



## Post-conditions

* The user is registered in the system

## Main Success Scenario (Basic Flux)

1. User starts the registration process.
2. The system requests the necessary data.
3. User inserts the necessary data.
4. The system validates the introduced data and asks for confirmation.
5. The User confirms.
6. The system register the user and notifies the user of the operation success.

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
 >		1. System notifies the Data Administrator.
 >		2. System allows the Data Administrator to change the data.
 >
 		> 2a. The user changes the data. Use case continues.
 		> 2b. The user does not change the data. Use case ends.

 5a. The system detects the introduced unique code (email) already exists in the databse.
 >		1. System notifies the Data Administrator with a specific mesasge and HTTP code.
 >		2. System allows the Data Administrator to change the data (step 3).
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
  
In order to provide a safe way to register users and manage user roles the following techniques were implemented (mostly in the back-end MDV):

-When a user is registered it will always have the role of 'User'.
-When a user is registered its password is hashed before it is stored.
-When the system starts in a blank database theres a boostrap that will create a user with a role of 'Admin'
-The password of that 'Admin' user is randomly generated and sent to the Admin email
-When there is a need to register more Admins or Managers, they must register first as user and then the first Admin can change their roles.


### 3.1.2. Implementation Views

#### 3.1.2.1 Sequence Diagram

![SequenceDiagram1.svg](SequenceDiagram1.svg)

#### 3.1.2.2 Class Diagram

![RegisterUserCD.svg](RegisterUserCD.svg)

## 3.2. Applied Patterns


- IOD : Inversion of Dependency is used as the service is injected into the component.
- DTO: Used to transfer data between the system and with back-end (MDV)

## 3.3. Tests 

### 3.3.1 Unit Tests

Unit Tests are found within the same folder as the class it is testing

### 3.3.1.1 Component Layer

In the controller layer tests were realized with full isolation from other layers with the usage of Jest spy

It was tested:
-If a user  successfully created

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

-If a user was successfully created with all the correct attributes.


-If a user failed to create with invalid in name.

-If a user failed to create with invalid in email.

-If a user failed to create with invalid in password.

-If a user failed to create with invalid in street.

-If a user failed to create with invalid in city.

-If a user failed to create with invalid in country.

-If a user failed to create with invalid in date of birth.




### 3.3.2 Integration Tests

### 3.3.2.1 Controller layer -> Service layer -> Domain layer

Integration Tests are found within app->test folder

It was tested:
-If a user was successfully created with all the correct attributes.

-If an error coming from the server is correctly handled

-If a user failed to create if he was too young.

-If a user failed to create with invalid in name.

-If a user failed to create with invalid in email.

-If a user failed to create with invalid in password.

-If a user failed to create with invalid in street.

-If a user failed to create with invalid in city.

-If a user failed to create with invalid in country.

-If a user failed to create with invalid in date of birth.

-If a user failed to create with email already taken.



### 3.3.2.1 E2E Tests

E2E test were made in protractor and are inside E2E folder

It was tested:
-If a user was successfully created with all the correct attributes.

-If a user failed to create if its email was already taken.

-If a user failed to create with invalid in name.

-If a user failed to create with invalid in email.

-If a user failed to create with invalid in password.

-If a user failed to create with invalid in street.

-If a user failed to create with invalid in city.

-If a user failed to create with invalid in country.

-If a user failed to create with invalid in date of birth.


# 4. Implementation



## 4.1 Relevant Commits



Rogério Alves (1171250)
[SP03][US:5102[Implementation][refs issue #53 ] [ fixed a bug in spa when the role was in upper or lower case ]

→ <<cset c442d43df378>>




Rogério Alves (1171250)
[SP03][US:5102[Implementation][refs issue #53 ] [ added user registration , still needs to be fixed]

→ <<cset c912cab91136>>



Rogério Alves (1171250)
[SP03][US:5102][Tests][refs issue #53 ] [ unit, integration and E2E tests for login and register user in SPA]

→ <<cset 379b8a2ee6b0>>


Rogério Alves (1171250)
[SP03][US:5102][Bug][refs issue #53 ] [ fixed a bug that happened when the error message was not being replace by success message when it was suposed, in retrivepassword component]

→ <<cset f1415275b6d8>>


Rogério Alves (1171250)
[SP03][US:5102][Bug][refs issue #53 ] [ changed the message that is displayed when user tries to retrieve the password ]

→ <<cset 450753c1688a>>


Rogério Alves (1171250)
[SP03][US:5102][Implementation][refs issue #53 ] [ Improved visual for retrieve password functionality]

→ <<cset e615db67a222>>










