# SPA

## Technical Decisions ##

- The team was given a few options relative to which tool to use:

	* In the majority of the SPA the team decided upon the usage of Angular 11
	* In the 3d visualizer the team decided upon the usage of Three.js
	* In the map representation the team decided upon the usage of ThreeBox (which used both Three.js and MapBox)

## Structural Decisions ##

- Upon analysis two different possibilities were contemplated by the team relative to the communication with MDR:
	- Making multiple requests when necessary
	- Creating a new request in MDR for each specific case in the SPA when the need arose

	The second option would allow less requests to be made and possibly less times acessing the database, yet it would imply a constant evolution of the MDR, and if the MDR was to be adapted whenever a new requirement was to be added, should the team also adapt the MDR were a new future system to be added aswell?

	With this in mind the team decided upon the first option.

- Two different possibilities were contemplated by the team relative to the UI forms:
	* Usage of reactive forms
	* Usage of template-driven forms

	Due to the added simplicity of using template-driven forms compared to reactive forms, the possibility of using ngForm which is an angular feature that allows to efficently add some interesting features (i.e: AutoSuggestionBox for Node names) and admittedly somewhat influenced by the article present in http://www.deanpdx.com/2020/02/15/angular-reactive-vs-template-driven-forms.html the team decided to use template-driven forms.

- Two different possibilities were contemplated in the design of the use case of importing the xml file:
	* SPA sends the same file to both MDR, MDV
    * SPA sends the file to MDV and MDV sends it to MDR before importing.

    Due to simplicity we opted for the first option as the method in SPA responsible to upload the file to MDR was already prepared to upload the file to one more component, only a minor change was needed.

- Two different possibilities were contemplated in the design of the use case of affecting drivers to workblocks:
    * Planning server sends the result data of GA algorithm to MDV and SPA
    * Planning server sends the result data of GA algorithm to SPA only and then SPA sends to MDV

	We opted for the second one for two reasons, the first was that the post request from planning to MDV was failing for no apparent reason while the response of the spa request worked and second was because by sending it to SPA only
and then from SPA to MDV we can offer the admin a choice to persist or not the result after he is able to see it.
So it was a clear choice for us because we only have advantages with this option.
 



## Logical View ##

![logical-level3.svg](logical-level3.svg)


### Process View
![N1-VP-US5107](../../docs/UserStories/US5107/SD_US5107.svg)

### Implementation View
![N3-VI-SPA](Impl-level3.svg)