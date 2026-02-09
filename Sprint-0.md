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
