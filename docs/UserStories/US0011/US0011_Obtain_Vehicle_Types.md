# US0011 - Obtain Vehicle Types
=======================================

# 1. Requirements

* As a Data Administrator I want to obtain the list of vehicle types.

This requirement must allow the Data Administrator to obtain the list of vehicle types.

## Special Requirements

-

## List of Data and Technological Variations

-

# 2. Analysis

## Brief Format

The Data Administrator starts obtaining the vehicle types. The system shows the vehicle types to the user and notifies the user of the success of the operation.

## SSD

![SSD_US0011.svg](SSD_US0011.svg)

## Complete Format

### Main Actor

* Data Administrator

## Interested Parts and their Interests

* Data Administrator: wants to obtain the vehicle types list for usage and visualization purposes

## Pre-conditions

- 

## Post-conditions

-

## Main Success Scenario (Basic Flux)

1. Data Administrator starts obtaining the vehicle types.
2. The system returns the vehicle types list.

## Extensions (Alternative Fluxes)

-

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

![SD_US0011.svg](SD_US0011.svg)

#### 3.1.2.2 Class Diagram

![CD_US0011.svg](CD_US0011.svg)

## 3.1.2.3. Rest Resource

![REST_US0011.svg](REST_US0011.svg)


## 3.2. Applied Patterns

- The Onion Architectural Pattern was followed which implies the use of:
	* Responsability Separation
	* Inversion of dependencies
- Mappers

## 3.3. Tests 

### 3.3.1 Unit Tests

(To be tested)

### 3.3.2 Integration Tests

(To be tested)

# 4. Implementation

## 4.1. Conformity with Design

### 4.1.1 At Application Level

All design decisions were strictly followed

## 4.2 Relevant Commits

**Implementation**
[SP02][US:0011][Implementation][refs issue #49 ] [Fully implemented the use case]

→ <<cset a900cd33ec1c>>

# 5. Integration/Demonstration

-

# 6. Observations

-