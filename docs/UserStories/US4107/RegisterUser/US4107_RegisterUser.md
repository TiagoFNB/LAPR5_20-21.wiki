# US5007 - Register a new user
=======================================

# 1. Requirements

* As a User i want to be able to register in the system

This requirement must allow the User to register in the system by specifying his name, email, date of birth, address and password.



## Special Requirements



## List of Data and Technological Variations

- For password hashing it was used PasswordHasher functionality of .Net.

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
  
In order to provide a safe way to register users and manage user roles the following techniques were implemented:

-When a user is registered it will always have the role of 'User'.
-When a user is registered its password is hashed before it is stored.
-When the system starts in a blank database theres a boostrap that will create a user with a role of 'Admin'
-The password of that 'Admin' user is randomly generated and sent to the Admin email
-When there is a need to register more Admins or Managers, they must rregister first as user and then the first Admin can change their roles.


### 3.1.2. Implementation Views

#### 3.1.2.1 Sequence Diagram

![SequenceDiagram1.svg](SequenceDiagram1.svg)

#### 3.1.2.2 Class Diagram

![RegisterUserCD.svg](RegisterUserCD.svg)

## 3.2. Applied Patterns


- IOD : Inversion of Dependency is used as the service is injected into the component.
- Onion Acrchitecure  : Pure domain classes and full onion achitecture was implemented where each layer only depends on layers above them.
- Repository Patrtern: A repository for each Aggregate root was implemented and a generic Base Repository
- DTO: used to transfer data between the software and the outside.

## 3.3. Tests 

### 3.3.1 Unit Tests

Unit Tests are found within xUnitTestMDV project inside same solution in the UserTest->UnitTest folder

### 3.3.1.1 Controller Layer

In the controller layer tests were realized with full isolation from other layers with the usage of moq

It was tested:
-If a user  successfully created

-If an error coming from the database is correctly handled

-If an error coming from a local validation is correctly handled



### 3.3.1.2 Service Layer

In the service layer tests were realized with full isolation from other layers with the usage of moq

It was tested:


-If a user was successfully created

-If an error coming from a domain object creation is correctly handled

-If an error coming from a local validation is correctly handled



### 3.3.1.2 Domain Layer



It was tested:

-If a user was successfully created with all the correct attributes.

-If a user failed to create if he was too young.

-If a user failed to create with invalid in name.

-If a user failed to create with invalid in email.

-If a user failed to create with invalid in password.

-If a user failed to create with invalid in street.

-If a user failed to create with invalid in city.

-If a user failed to create with invalid in country.

-If a user failed to create with invalid in date of birth.




### 3.3.2 Integration Tests

### 3.3.2.1 Controller layer -> Service layer -> Domain layer

Unit Tests are found within xUnitTestMDV project inside same solution in the UserTest->IntegrationTest folder

It was tested:
-If a user was successfully created with all the correct attributes.

-If a user failed to create if he was too young.

-If a user failed to create with invalid in name.

-If a user failed to create with invalid in email.

-If a user failed to create with invalid in password.

-If a user failed to create with invalid in street.

-If a user failed to create with invalid in city.

-If a user failed to create with invalid in country.

-If a user failed to create with invalid in date of birth.

-If a user failed to create with email already taken.



### 3.3.2.1 System Tests

System tests were realized with the usage of postman.

It was tested:
-If a user was successfully created with all the correct attributes.

-If a user failed to create if he was too young.

-If a user failed to create with invalid in name.

-If a user failed to create with invalid in email.

-If a user failed to create with invalid in password.

-If a user failed to create with invalid in street.

-If a user failed to create with invalid in city.

-If a user failed to create with invalid in country.

-If a user failed to create with invalid in date of birth.

-If a user failed to create with email already taken.

# 4. Implementation



## 4.1 Relevant Commits


[SP03][US:4107[Implementation][refs issue #79 ] [ On last commit implemented interfaces to services, misspelled the reference of the issue, added global validation for user registration (by email) , added a method to retrieve a user from database by Email]

→ <<cset e0fa8425df20>>




[SP03][US:4107[Implementation][refs issue #79 ] [Added bootstrap for all 3 roles (User, Manager, Admin) , User with Admin role bootstrap, and email service for when a user is registered to receive its password]

→ <<cset a23ae304f0ac>>


[SP03][US:4107[Implementation][refs issue #79 ] [Added authorization to create new roles, all users starts as "User" and the admin (boostrapped) have rights to change the role of a User]

→ <<cset 54a9b2f46312>>


[SP03][US:4107[Implementation][refs issue #79 ] [Added some settings and validations]

→ <<cset 864ecc29a7fa>>


[SP03][US:4107[Implementation][refs issue #79 ] [Changed Primary Keys From Guid to string that represents the business identity, added sln file]

→ <<cset a87c512b66d6>>

[SP03][US:4107[Implementation][refs issue #79 ] [Tests for Role class, created an Xunit project for testing]

→ <<cset 55002f48191c>>


[SP03][US:4107[Implementation][refs issue #79 ] [Changed the route from /api/ to /mdvapi/ so theres a clear distinction between this api and MDR api]

→ <<cset b26c38ba9cb3>>



[SP03][US:4107][Tests][refs issue #79 ] [unit tests for user domain, controller, services and mappers, and integration tests for register user ]

→ <<cset b3aa141dc716>>



[SP03][US:4107][Tests][refs issue #79 ] [System tests for register/login users]

→ <<cset f043a9a25111>>


[SP03][US:4107][Implementation][refs issue #79 ] [Functionality to retrieve lost password ]

→ <<cset 7bc4d08d0803>>



[SP03][US:4107][Implementation][refs issue #79 ] [Functionality to retrieve lost password ]

→ <<cset ff981314f185>>


[SP03][US:4107][Tests][refs issue #79 ] [fixed tests to support retrieve password functionality, needed to mock password hasher in user service becouse needs it in constructor, DI]

→ <<cset 395fbbf09519>>


[SP03][US:4107][Implementation][refs issue #79 ] [Retrive password functionality -Implementation]

→ <<cset ec36274b56b8>>