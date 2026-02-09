## MVP Scope

The Minimum Viable Product (MVP) of the system will focus on **supporting preliminary territorial suitability analysis for the installation of wind farms**, enabling users to identify potential zones in a fast and well-supported manner.

The MVP will include the following functionalities:

- Creation and management of wind energy evaluation projects.
- Definition of a geographic study area.
- Selection of a limited set of predefined technical, environmental, and territorial criteria.
- Assignment of weights to criteria using a basic multicriteria analysis method.
- Execution of the suitability analysis over a territory discretized into hexagonal cells using the H3 index.
- Visualization of results through interactive maps and classification of areas into suitability levels (optimal, moderate, and not suitable).
- Access to results and basic explanations regarding the contribution of criteria to the final score.

The MVP **does not include** in this phase:
- Integration with real-time sensors or live data sources.
- Advanced energy production calculations or performance simulations.
- Automatic optimization of wind turbine placement.
- Integration with external governmental or energy systems.
- Economic or financial analysis of wind energy projects.

This scope allows validation of the system’s value as a decision support to

# System Dimensions and Non-Functional Requirements

This section defines the operational boundaries and quality attributes of the **DSS Prototype**. As a research-oriented academic prototype developed for Universidad EAFIT, the focus is on functional validation and methodological accuracy rather than technological or industrial deployment decisions.

---

## 1. System Dimensions

The following metrics define the expected scale and capacity of the prototype during its evaluation phase:

- **User Concurrency:**  
  The prototype is designed to support **1 to 5  concurrent analysis sessions**. It is intended for individual research workflows and small-group academic evaluation scenarios.

- **Processing Response Time:**  
  The execution of the Multi-Criteria Decision Analysis (MCDA) should provide results in **less than 5 seconds** for a standard regional study, ensuring a smooth exploratory experience during demonstrations.

- **Geospatial Data Volume:**  
  The system is optimized to process datasets discretized into **thousands of H3 hexagonal cells** at a medium spatial resolution suitable for regional analysis. For the prototype phase, the geographic scope is limited to selected pilot regions.

- **Request Frequency:**  
  The system operates on an **on-demand execution model**. Analyses are triggered explicitly by the user and are not part of continuous or real-time processing.

- **Operational Scope:**  
  The system is a **Decision Support System (DSS)** intended for academic research, methodological validation, and preliminary site suitability exploration. It functions as a proof-of-concept for wind energy location analysis.

---

## 2. Non-Functional Requirements (NFR)

The quality attributes of the system are defined independently of any specific implementation technology:

| ID | Attribute | Description |
|:--- |:--- |:--- |
| **NFR-01** | **Usability** | The prototype shall provide a clear and understandable interaction flow, allowing users to configure criteria and interpret results without requiring specialized GIS expertise. |
| **NFR-02** | **Performance** | The system should execute geospatial processing and multicriteria evaluation efficiently enough to support interactive academic exploration. |
| **NFR-03** | **Traceability (XAI)** | The system must record all criteria, weights, and parameters used in each analysis, providing explanations that justify the final suitability scores. |
| **NFR-04** | **Extensibility** | The design should allow the conceptual integration of additional criteria, datasets, or evaluation methods in future academic iterations. |
| **NFR-05** | **Maintainability** | The prototype should follow a modular and well-documented structure to facilitate updates or modifications by future development teams. |
| **NFR-06** | **Security** | The system shall include basic access control mechanisms to prevent unauthorized modification of analysis configurations and results. |
| **NFR-07** | **Portability** | The prototype should be deployable or executable across common academic computing environments without strict platform dependencies. |
| **NFR-08** | **Reproducibility** | The system must generate consistent results when executed multiple times with identical input parameters and datasets. |
| **NFR-09** | **Scalability** | The system architecture shall conceptually support an increased number of criteria or spatial units without altering the core analysis workflow. |
| **NFR-10** | **Availability** | The prototype shall be available during scheduled evaluation and demonstration periods within the academic context. |

## Functional Requirements (FR)

This section describes the core functionalities that the **DSS Prototype** must provide in order to support the identification of suitable areas for wind farm installation within an academic and research-oriented context.

| ID | Functional Requirement | Description |
|:--- |:--- |:--- |
| **FR-01** | Project Creation | The system shall allow users to create and manage analysis projects that define a specific study area and evaluation context. |
| **FR-02** | Criteria Definition | The system shall allow users to define evaluation criteria (e.g., wind potential, environmental constraints, infrastructure proximity) to be used in suitability analysis. |
| **FR-03** | Criteria Weight Assignment | The system shall allow users to assign relative weights to each criterion to reflect their importance in the multicriteria evaluation. |
| **FR-04** | Geospatial Area Selection | The system shall allow users to define or select a geographic area of interest for analysis at a regional scale. |
| **FR-05** | H3 Spatial Discretization | The system shall discretize the selected geographic area into H3 hexagonal spatial units for consistent spatial analysis. |
| **FR-06** | MCDA Execution | The system shall execute a Multi-Criteria Decision Analysis (MCDA) method using the configured criteria and weights. |
| **FR-07** | Suitability Scoring | The system shall compute a suitability score for each H3 spatial unit based on the MCDA results. |
| **FR-08** | Suitability Classification | The system shall classify spatial units into qualitative suitability levels (e.g., suitable, moderately suitable, not suitable). |
| **FR-09** | Result Visualization | The system shall present the analysis results in a structured and interpretable format, suitable for academic evaluation and discussion. |
| **FR-10** | Analysis Traceability | The system shall store the configuration and parameters used in each analysis to support result interpretation and reproducibility. |



## Domain Modeling

Domain modeling describes the main entities that compose the decision support system for identifying optimal areas for the installation of wind farms, as well as the relationships between them. The model aims to represent in a structured manner the complete analysis workflow, from project management to the generation and explanation of results.

### Main Entities

- **User**: Represents the system users. A user can create and manage multiple wind energy analysis projects and holds a specific role within the platform.

- **Project**: Corresponds to a specific wind farm suitability assessment. A project groups the general information of the analysis, the study area, and the criterion configurations required for its execution.

- **Criterion**: Defines the factors used to evaluate the suitability of an area, such as wind speed, environmental restrictions, or proximity to electrical infrastructure. Criteria are reusable across different projects.

- **Model_Configuration**: An intermediate entity that relates a project to its associated criteria, allowing a specific weight to be assigned to each criterion according to its importance in the multicriteria analysis.

- **Analysis_Execution**: Represents the execution of a multicriteria analysis for a given project. It stores information such as execution date, weighting method, and algorithm version used.

- **H3_Cell**: Represents the spatial discretization of the territory using hexagonal cells based on the H3 index. Each cell corresponds to the minimum geographic unit of analysis.

- **Suitability_Result**: Stores the analysis results for each H3 cell, including the overall score obtained and the final suitability classification (optimal, moderate, or not suitable).

- **XAI_Explainability**: Allows recording the contribution of each criterion to the final suitability result, providing a technical justification that facilitates traceability and understanding of the decision-making process.

### Domain Relationships

- A **User** can manage one or more **Projects**.
- A **Project** can have multiple criterion configurations through **Model_Configuration**.
- A **Project** can be executed multiple times through different **Analysis_Execution** instances.
- Each **Analysis_Execution** generates multiple **Suitability_Results**, one for each evaluated **H3_Cell**.
- Each **Suitability_Result** can be associated with multiple **XAI_Explainability** records detailing the individual contribution of the criteria.


<img width="937" height="600" alt="image" src="https://github.com/user-attachments/assets/0d40a3c5-e101-4cee-b18f-3a815518679b" />





Mockup

<img width="1200" height="600" alt="image" src="https://github.com/user-attachments/assets/16a93630-c5fc-40d7-85df-7784b30c7550" />


[Mockup Prototipo.html](https://github.com/user-attachments/files/25194605/Mockup.Prototipo.html)
