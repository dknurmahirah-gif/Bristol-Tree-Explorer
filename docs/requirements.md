# Requirements

## User Needs

### User stories
**UC1: View the widest trees –**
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

_**UC1 – View the widest trees**_

| UC1 | View the widest trees | 
| -------------------------------------- | ------------------- |
| **Description** | **Goal**: To allow residents to discover up to 10 of the widest trees. <br> **Source**: UC1 user story and Business benefits section in the Planning document. |
| **Actors** | **Main**: Resident. <br> **Supporting**: Open Data Bristol Platform. |
| **Assumptions** | **Before**: Resident has access to the application and the platform is available. <br> **After**: Up to 10 of the widest trees are displayed in ranked order. |
| **Steps** | 1. Resident opens the application. <br> 2. System requests tree records with trunk widths of at least 100 cm from the Open Data Bristol Platform. <br> 3. System extracts numerical widths, ranks the trees and displays up to 10 trees with their common name, site name and trunk width. <br> 4. Resident may select a tree to view it on the map (UC2). |
| **Variations** | 2a. If the platform is unavailable, the system displays an error message and an option to retry. <br> 3a. If a trunk width is missing or cannot be converted into a number, the system excludes the tree from the ranking. |
| **Issues** | Trunk widths are stored as text and may contain inconsistent formats or spelling errors. |


_**UC2 – View a tree on the map**_

| UC2 | View a tree on the map | 
| -------------------------------------- | ------------------- |
| **Description** | **Goal**: To allow residents to locate a tree on the map and see nearby landmarks and paths. <br> **Source**: UC2 user story and Business benefits section in the Planning document. |
| **Actors** | **Main**: Resident. <br> **Supporting**: Map service. |
| **Assumptions** | **Before**: A tree has been selected and the Map service is available. <br> **After**: The map displays the tree’s location and details. |
| **Steps** | 1. Resident selects a tree. <br> 2. System requests the map from the Map service. <br> 3. System displays the map with the tree’s location marked, its details and nearby landmarks and paths. <br> 4. Resident may move or zoom the map. |
| **Variations** | 2a. If the Map service is unavailable, the system displays the tree’s details without the map and shows an error message. |
| **Issues** | The marker is only as accurate as the location recorded by the council. |


_**UC3 – Filter by species**_

| UC3 | Filter by species | 
| -------------------------------------- | ------------------- |
| **Description** | **Goal**: To allow residents to find up to 10 trees of a selected species. <br> **Source**: UC3 user story and Business benefits section in the Planning document. |
| **Actors** | **Main**: Resident. <br> **Supporting**: Open Data Bristol Platform. |
| **Assumptions** | **Before**: The Resident has opened the application and the platform is available. <br> **After**: Up to 10 matching trees with trunk widths of at least 100 cm are displayed in ranked order. |
| **Steps** | 1. Resident opens the species filter. <br> 2. System requests, cleans and displays the available species names from the Open Data Bristol Platform. <br> 3. Resident selects a species. <br> 4. System requests matching tree records with trunk widths of at least 100 cm, ranks them by width and displays up to 10 trees. <br> 5. Resident may select a tree to view it on the map (UC2). |
| **Variations** | 2a, 4a. If the platform is unavailable, the system displays an error message and an option to retry. <br> 4b. If no trees match the selected species and minimum width, the system displays a "No wide trees found" message. |
| **Issues** | Species names may contain missing values, inconsistent formatting or trailing spaces. |




![Use case diagram for Bristol Tree Explorer](images/use-case.png)

## Software Requirements Specification
### Functional requirements

| ID | Requirement | Use case |
| --- | --- | --- |
| FR1 | The system shall request tree records with trunk widths of at least 100 cm from the Open Data Bristol Platform. | UC1 |
| FR2 | The system shall convert trunk width values into numbers and rank the trees from widest to narrowest. | UC1 |
| FR3 | The system shall display up to 10 of the widest trees, showing each tree's common name, site name and trunk width. | UC1 |
| FR4 | The system shall exclude trees with missing trunk widths or widths that cannot be converted into numbers from the ranking. | UC1 |
| FR5 | The system shall display an error message and allow the resident to retry when the Open Data Bristol Platform is unavailable. | UC1, UC3 |
| FR6 | The system shall allow the resident to select a tree from the results to view its location on the map. | UC1, UC2, UC3 |
| FR7 | The system shall display a map showing the selected tree's location, details and nearby landmarks and paths. | UC2 |
| FR8 | The system shall allow the resident to move and zoom the map. | UC2 |
| FR9 | The system shall display the selected tree's details and an error message when the Map service is unavailable. | UC2 |
| FR10 | The system shall present a cleaned list of available species from which the resident can select a species. | UC3 |
| FR11 | The system shall display up to 10 of the widest trees belonging to the selected species, with trunk widths of at least 100 cm. | UC3 |
| FR12 | The system shall display the message "No wide trees found" when no trees match the selected species and minimum trunk width. | UC3 |


### Non-Functional Requirements

| ID | Quality | Requirement | Use case |
| --- | --- | --- | --- |
| NFR1 | Efficiency | The system shall display the tree results within 5 seconds after receiving a response from the Open Data Bristol Platform. | UC1, UC3 |
| NFR2 | Usability | The system shall display trunk widths with the unit "cm" and show "Not recorded" when a tree's common name or site name is missing. | UC1, UC2, UC3 |
| NFR3 | Portability | The system shall display its content without horizontal scrolling on screens with a minimum width of 360 pixels. | UC1, UC2, UC3 |
| NFR4 | Compliance | The system shall display an attribution to the Open Government Licence version 3.0 in the application footer. | UC1, UC2, UC3 |
