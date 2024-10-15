# MDR

## Structural Decisions ##

- Upon analysis two different possibilities were contemplated by the team relative to Mock creation:
	- Automatic mocks (Using an external testing framework i.e: Jest)
	- Manual mocks (Mannually creating mock classes to simulate returns)

	Although the second option allows for more control and does not require the team to learn a new framework it would still require a substantially larger amount of time to implement, therefore the team decided upon the first option.

## Logical View ##

Alternative based on an architecture of superimposed layered 

![N3-VL-MDR-alt1](../../SAD/diagramas/nivel3/MDR/N3-VL-MDR-alt1.png)

Alternative based on an architecture of concentric layered (Onion):

![N3-VL-MDR-alt2](../Systems-docs/MDR/logical-level3.svg)

Onion alternative was adopted.

### Process View

#### SD US01
![N1-VP-US1](../../docs/UserStories/US0001/SD_US001.svg)



### Vista de Implementação
![N3-VI-MDR-alt2](../../SAD/diagramas/nivel3/MDR/N3-VI-MDR-alt2.png)

Alguns detalhes mais (se existissem mais do que 4 níveis, podia ser considerado nível 4):

![N3.1-VI-MDR-alt2](../../SAD/diagramas/nivel3/MDR/N3.1-VI-MDR-alt2.png)