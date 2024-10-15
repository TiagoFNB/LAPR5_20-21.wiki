# US5212 - List vehicle Duties
=======================================

# 1. Requirements

* As a User I want to view the list of vehicle duties.

This requirement must allow the User to view and filter the list of vehicle duties.

## Special Requirements

-

## List of Data and Technological Variations

-

# 2. Analysis

## Brief Format

The User starts the viewing of the vehicle duties. The system shows the user the vehicle duties.

## SSD

![SSD_US5212.svg](SSD_US5212.svg)

## Complete Format

### Main Actor

* User

## Interested Parts and their Interests

* Data Administrator: wants to check if new data was inputted in the system.
* Manager: wants to check which vehicle duties exist in the system to be able to plan new data to input in the system.
* Client: wants to check which vehicle duties exist in the system. 

## Pre-conditions

-

## Post-conditions

-

## Main Success Scenario (Basic Flux)

1. User starts the viewing of the vehicle duties.
2. The system shows the user the vehicle duties.

## Extensions (Alternative Fluxes)

 *a. User requests to cancel the operation.
 >		Use case ends.

 3. User inputs filters for the vehicle duties.
 >		1. System shows new list of vehicle duties that fullfills the criteria.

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

![SD_US5212.svg](SD_US5212.svg)

#### 3.1.2.2 Class Diagram

![CD_US5212.svg](CD_US5212.svg)

#### 3.1.2.3 Rest Resource

When obtaining the vehicle duties for the table.

![REST_US5212_2.svg](REST_US5212_2.svg)

When obtaining the workblocks of a vehicle duty for the table.

![REST_US5212_1.svg](REST_US5212_1.svg)

## 3.2. Applied Patterns

- MVC : Each user story is organized into it's own corresponding Model, View and Controller. (Model is the object representation that holds the introduced values, View is the UI the user sees, Controller coordinates whathever happens in the view interactions),there is also a domain object that does a few local validations, a service is also used whenever http communication occurs.

## 3.3. Tests 

-

# 4. Implementation

## 4.1. Conformity with Design

### 4.1.1 At Application Level

A correction could be applied which would be converting the vehicleduty upon receival from the MDV into it's domain object and then unto it's corresponding DTO, instead of converting to a DTO and then to another DTO. The rest of the US falls into conformity with the design.

## 4.2 Relevant Commits

**Implementation**
[SP04] [US:5212] [Implementation] [refs issue #100] [Added Component, Template and necessary DTOs . Updated vehicle duty service ]

→ <<cset 6e88c18e141b>>

[SP04] [US:5212] [Implementation] [refs issue #100] [Implemented mappers necessary for this use case and updated service method ]

→ <<cset 77e48d7714e4>>

[SP04] [US:5212] [Implementation] [refs issue #100] [Minor refactor in component ]

→ <<cset 4eb6c088a2c7>>

# 5. Integration/Demonstration

-

# 6. Observations

-