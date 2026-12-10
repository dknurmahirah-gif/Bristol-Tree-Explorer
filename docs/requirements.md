# Requirements

## User Needs

### User stories
**UC1: View the widest tree –**
As a resident, I want to see the trees with the widest trunks, so that I can easily find and visit the largest and most impressive landmark trees in Bristol.

**UC2: View a tree on the map –**
As a resident, I want to see where a tree is, so that I can locate its spot on the map and see what landmarks or paths are nearby.

**UC3: Filter by species –**
As a resident, I want to filter the trees by species, so that I can just browse through the information I need instead of scrolling through every tree.

### Actors
- **Resident** – the user who is interested in exploring, learning about, and discovering information about trees in Bristol.

- **Open Data Bristol Platform** – the data provider that supplies the tree dataset and makes the information publicly accessible. 

- **Map service** – the service that provides the map background, including streets, parks, paths and landmarks, on which the application displays tree locations.

- **Maintainer** – the creator and developer, responsible for building, updating and maintaining the application to ensure it functions correctly.

### Use Cases
_**UC1 – View widest trees**_
| UC1 | View widest trees | 
| -------------------------------------- | ------------------- |
| **Description** | **Goal**: To allow residents to discover the 10 widest trees. <br> **Source**: UC1 user story and Business Benefits section in the Planning document. |
| **Actors** | **Main**: Resident. <br> **Supporting**: Open Data Bristol Platform. |
| **Assumptions** | **Before**: Resident has access to the application and the platform is available. <br> **After**: The 10 widest trees are displayed in ranked order.
| **Steps** | 1. Resident opens the application. <br> 2. System requests tree records with trunk widths of at least 100 cm from the Open Data Bristol Platform. <br> 3. System extracts numerical widths, ranks the trees and displays the top 10 with their common name, site name and trunk width. <br> 4. Resident may select a tree to view it on the map (UC2). |
| **Variations** | 2a. If the platform is unavailable, the system displays an error message and an option to retry. <br> 3a. If a trunk width is missing or cannot be converted into a number, the system excludes the tree from the ranking. |
| **Issues** | Trunk widths are stored as text and may contain inconsistent formats or spelling errors. |


_**UC2 – View a Tree on the Map**_
| UC2 | View a tree on the map | 
| -------------------------------------- | ------------------- |
| **Description** | **Goal**: To allow residents to locate a tree on the map and see nearby landmarks and paths. <br> **Source**: UC2 user story and Business Benefits section in the Planning document. |
| **Actors** | **Main**: Resident. <br> **Supporting**: Map Service. |
| **Assumptions** | **Before**: A tree has been selected and the Map Service is available. <br> **After**: The map displays the tree’s location and details.
| **Steps** | 1. Resident selects a tree. <br> 2. System requests the map from the Map Service. <br> 3. System displays the map with the tree’s location marked, its details and nearby landmarks and paths. <br> 4. Resident may move or zoom the map. |
| **Variations** | 2a. If the Map Service is unavailable, the system displays the tree’s details without the map and shows an error message. |
| **Issues** | The marker is only as accurate as the location recorded by the council. |


TODO: Your Use-Case diagram should include all use-cases.

![Insert your Use-Case Diagram Here](images/use-case.png)

## Software Requirements Specification
### Functional requirements
TODO: create a list of functional requirements. 
    e.g. "The system shall ..."
    Give each functional requirement a unique ID. e.g. FR1, FR2, ...
    Indicate which UC the requirement comes from.


### Non-Functional Requirements
TODO: Consider one or more [quality attributes](https://en.wikipedia.org/wiki/ISO/IEC_9126) to suggest a small number of non-functional requirements.
Give each non-functional requirement a unique ID. e.g. NFR1, NFR2, ...

Indicate which UC the requirement comes from.
