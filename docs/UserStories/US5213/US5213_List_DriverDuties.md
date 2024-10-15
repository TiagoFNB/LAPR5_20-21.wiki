# US5213 - List Driver Duties
=======================================

# 1. Requirements

* As a User I want to view the list of driver duties.

This requirement must allow the User to view and filter the list of driver duties.

## Special Requirements

-

## List of Data and Technological Variations

-

# 2. Analysis

## Brief Format

The User starts the viewing of the driver duties. The system shows the user the driver duties.

## SSD

![SSD_US5213.svg](SSD_US5213.svg)

## Complete Format

### Main Actor

* User

## Interested Parts and their Interests

* Data Administrator: wants to check if new data was inputted in the system.
* Manager: wants to check which driver duties exist in the system to be able to plan new data to input in the system.
* Client: wants to check which driver duties exist in the system. 

## Pre-conditions

-

## Post-conditions

-

## Main Success Scenario (Basic Flux)

1. User starts the viewing of the driver duties.
2. The system shows the user the driver duties.

## Extensions (Alternative Fluxes)

 *a. User requests to cancel the operation.
 >		Use case ends.

 3. User inputs filters for the driver duties.
 >		1. System shows new list of driver duties that fullfills the criteria.

## Frequency Of Ocurrence

-

## Open Questions

-

# 3. Design

## 3.1. Functionality Realization
        
### 3.1.1 Structural Decisions
  
-

### 3.1.2. Implementation Views

#### 3.1.2.1 Sequence Diagram

![SD_US5213.svg](SD_US5213.svg)

#### 3.1.2.2 Class Diagram

![CD_US5213.svg](CD_US5213.svg)

#### 3.1.2.3 Rest Resource

When obtaining the driver duties for the table.

![REST_US5213_1.svg](REST_US5213_1.svg)

When obtaining the workblocks for the table.

![REST_US5213_2.svg](REST_US5213_2.svg)

## 3.2. Applied Patterns

- MVC : Each user story is organized into it's own corresponding Model, View and Controller. (Model is the object representation that holds the introduced values, View is the UI the user sees, Controller coordinates whathever happens in the view interactions),there is also a domain object that does a few local validations, a service is also used whenever http communication occurs.

## 3.3. Tests 

-

# 4. Implementation

## 4.1. Conformity with Design

### 4.1.1 At Application Level

A correction could be applied which would be converting the driverduty upon receival from the MDV into it's domain object and then unto it's corresponding DTO, instead of converting to a DTO and then to another DTO. The rest of the US falls into conformity with the design.

## 4.2 Relevant Commits

**Implementation**
[SP04][US:5213][Implementation] [refs issue #96] [Added the driver duty listing page to the SPA. ]

→ <<cset 366a14d44bc4>>

[SP04][US:5213][Implementation] [refs issue #96] [Added mappers to the driver Duty, added the necessary gets to MDV. ]

→ <<cset df9c9e3917db>>

# 5. Integration/Demonstration

-

# 6. Observations

-