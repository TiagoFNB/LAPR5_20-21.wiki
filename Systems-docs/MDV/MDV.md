# MDV

## Technical Decisions ##

- The team was given a few options relative to which tool to use:

	* The MDV app and it's respective database were stored in the Microsoft Azure Cloud
	* The MDV app was to be developed in Asp.net core v5.0

## Structural Decisions ##

- Upon analysis two different possibilities were contemplated by the team relative to storing the data in the database:
	- Using manual mappers
	- Using the entity framework

	The first option would allow us to customize how our entities were mapped more freely than the second option, yet it would be a substantially bigger amount of work.

	With this in mind the team decided upon the second option.

	Note: Both options were found to be mutually exclusive therefore a different approach could not be used whathever the entity.

## Logical View ##

![logical-level3.svg](logical-level3.svg)


### Process View

#### SD US4107
![N1-VP-US4107](../../docs/UserStories/US4107/LoginUser/LoginUserSD.svg)

### Implementation View
![N3-VI-MDV](../../SAD/diagramas/nivel3/MDR/N3-VI-MDR-alt2.png)

Some more details:

![N3.1-VI-MDR-alt2](../../SAD/diagramas/nivel3/MDR/N3.1-VI-MDR-alt2.png)