# US0010 - Obtain Driver Types
=======================================

# 1. Requirements

* As a Data Administrator I want to obtain the list of driver types.

This requirement must allow the Data Administrator to obtain the list of driver types.

## Special Requirements

-

## List of Data and Technological Variations

-

# 2. Analysis

## Brief Format

The Data Administrator starts obtaining the driver types. The system shows the driver types to the user and notifies the user of the success of the operation.

## SSD

![SSD_US0010.svg](SSD_US0010.svg)

## Complete Format

### Main Actor

* Data Administrator

## Interested Parts and their Interests

* Data Administrator: wants to obtain the driver types list for usage and visualization purposes

## Pre-conditions

- 

## Post-conditions

-

## Main Success Scenario (Basic Flux)

1. Data Administrator starts obtaining the driver types.
2. The system returns the driver types list.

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

![SD_US0010.svg](SD_US0010.svg)

#### 3.1.2.2 Class Diagram

![CD_US0010.svg](CD_US0010.svg)

## 3.1.2.3. Rest Resource

![REST_US0010.svg](REST_US0010.svg)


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
[SP02][US:0010][Implementation][refs issue #48 ] [Fully implemented the use case]

→ <<cset 06d4406aebe6>>

# 5. Integration/Demonstration

-

# 6. Observations

-