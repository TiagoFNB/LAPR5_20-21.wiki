# Glossary and Acronyms


## Glossary

| **_Term_**                   	| **_Description_**                                           |
|:------------------------|:----------------------------------------------------------------|
| **Node** | A node is a point in the transport network that is important for the planning process. Examples of nodes are Depot, Relief Point, Stop.|
| **Depot** | A Depot is a place (usually belonging to the company) where vehicles that are not being used are parked.|
| **Relief Point** | A Relief Point is a node where it is possible to surrender crews. Depots are implicitly considered relief point.|
| **Crew Travel Times** | Time a crew needs to travel from one relief point to another.|
| **Path Segment** | Connection between two nodes, ex, Paredes-Cete.|
| **Path** | A path is a route corresponding to a sequence of 'Path Segment, ex., Paredes -> Cete -> Parada -> Recarei -> Aguiar |
| **Line** | A Line corresponds to a set of paths. A Line will have at least two routes in opposite directions. Sometimes you may have alternate routes that allow you to reinforce some areas covered by the line, eg, Metro C line Porto has the Campanhã - ISMAI route but also the Campanhã - Fórum Maia route.|
| **Trip** | A trip is the definition of the path time.|
| **Terminal** | A terminal is a location (node) at the beginning and / or end of the route.|
| **Time of Passage** | The time of passage indicates the time when a trip must pass at a given node.|
| **Vehicle Service** | A vehicle service corresponds to the daily working period of a vehicle.|
| **Work Block** | A work block is a set of trips made, without interruption, by the same vehicle, and with or without interruptions, by the same driver.|
| **Driver Service** | A driver service corresponds to a crew member's daily work period.|
| **Work Block** | A work block is composed of a driver duty, a vehicle duty and one or more trips. It is created after we know all the vehicle duties we need and it must obey certain rules.
| **Stage** | A stage is an uninterrupted period of time in which a driver or vehicle is at the service of the company. A service can have one or more stages, with the most common cases being services of one stage (or in a row), two stages and three stages.|
| **Network** | Set of all the elements that are part of the planning network: nodes, routes, lines, and types of vehicle. WGS84 - The WGS84 (World Geodetic System) is a standard used in cartography, geodesy and navigation. It is the reference of the coordinate system used by the Global Positioning System (GPS). Limites: -180.0000, -90.0000, 180.0000, 90.0000|
