# Sección 1. Generalidades del Proyecto.

## Descripción del problema y su solución software

El sector de investigación de la Universidad EAFIT, requiere un software que le permita identificar de manera eficiente las zonas más adecuadas para la instalación de granjas eólicas en el país. En este momento, el análisis de ubicación se realiza mediante investigaciones y consultas dispersas de información geográfica y meteorológica, lo cual implica mucho tiempo de análisis y riesgo de tomar decisiones poco óptimas.

Por ello, el cliente necesita un sistema que integre información relevante como características del terreno, restricciones ambientales y cercanía a redes eléctricas, y que procese estos datos mediante algoritmos para generar recomendaciones claras y visuales sobre las mejores ubicaciones posibles. Sumándole a esto que los resultados puedan visualizarse en mapas interactivos y gráficos que faciliten la toma de decisiones técnicas y estratégicas.

## Personas y roles del proyecto

| Foto | Nombre | Correo | Rol |
|------|--------|------|------|
| <img src="https://github.com/user-attachments/assets/6b239fa6-cf9f-4e26-8464-51687debf205" width="100">| Emmanuel Alvarez | ealvarezc1@eafit.edu.co | Scrum Master |
|  | Mateo Sepúlveda | msepulvede@eafit.edu.co | Backend |
|  | Erick Guerrero | eeguerrerr@eafit.edu.co | Backend |
|  | Fabian Buritica | faburiticc@eafit.edu.co | Frontend |
| <img src="https://github.com/user-attachments/assets/36591e7f-d225-42b8-b5a0-4b6cb96c3202" width="100">| Andres Toro | aftoroo@eafit.edu.co | Frontend |

## Público objetivo y contexto

**Público objetivo**

* Investigadores de la Universidad EAFIT
* Equipos académicos y técnicos que analizan proyectos de energía renovable
* Estudiantes e investigadores interesados en sistemas de información geográfica y toma de decisiones multicriterio

**Contexto de uso**

El sistema será utilizado en un entorno académico e investigativo, como herramienta de apoyo para estudios preliminares de ubicación de granjas eólicas. 

**Sistemas que interactúan**

* Sistemas de Información Geográfica (SIG)
* Fuentes de datos geográficos y meteorológicos
* Plataforma de visualización cartográfica
* Modelo multicriterio implementado en software

<img width="1195" height="408" alt="Captura de pantalla 2026-02-10 203948" src="https://github.com/user-attachments/assets/1b204b9c-c685-4702-be99-4880dfefec9e" />

## Descripción del proceso de interacción

1. El usuario define los criterios de evaluación relevantes para la ubicación de granjas eólicas.

2. El usuario asigna pesos relativos a cada criterio de acuerdo con su importancia en el proceso de toma de decisiones.

3. El sistema integra la información proveniente de diferentes fuentes de datos territoriales y climáticos.

4. Se aplica el modelo de análisis multicriterio para evaluar las diferentes zonas del territorio.

5. El sistema genera resultados y recomendaciones que permiten identificar y priorizar las zonas con mayor potencial para la instalación de granjas eólicas.

6. Los resultados se presentan mediante herramientas de visualización cartográfica, facilitando su análisis e interpretación por parte de los usuarios.

## Glosario de términos

* **Análisis multicriterio:** Técnica que permite evaluar alternativas considerando múltiples criterios y pesos para apoyar la toma de decisiones.

* **Sistema de apoyo a la toma de decisiones:** Software diseñado para asistir a los usuarios en la evaluación de escenarios complejos y la selección de alternativas.

* **Sistema de Información Geográfica (SIG):** Conjunto de herramientas que permiten capturar, almacenar, analizar y visualizar información geográfica.

* **Visualización cartográfica:** Representación gráfica de información territorial que facilita la comprensión y el análisis espacial.

* **Granja eólica:** Infraestructura destinada a la generación de energía eléctrica a partir del aprovechamiento del viento.

# Sección 2. Determinación de necesidades

## Requisitos Funcionales

1. Definir los criterios que se van a evaluar (ej. viento, restricciones ambientales).

2. Asignar importancia a los criterios mediante comparaciones por pares (AHP).

3. Ejecutar el análisis para calcular los pesos de cada criterio.

4. Dividir el área de estudio en celdas hexagonales (H3).

5. Calcular un puntaje de idoneidad para cada celda.

6. Clasificar las zonas como: adecuada, moderada o no adecuada.

7. Mostrar los resultados en un mapa.

8. Guardar los resultados del análisis.

9. Mostrar una explicación básica de cómo cada criterio influyó en el resultado.

**Tecnicas Utilizadas**

1. Entrevista con el cliente para entender el problema actual.

2. Revisión de la metodología AHP, para definir cómo se aplicaría en el sistema.

3. Definición de escenarios de uso, imaginando cómo un usuario usaría la herramienta paso a paso.

**Participantes**

- Fabián Andrés Buriticá Cardozo
- Andrés Felipe Toro Orrego
- Emmanuel Álvarez Castrillón
- Erick Eduardo Guerrero Roca
- Mateo Sepúlveda Escobar

## Análisis de la Competencia

**ArcGIS**
- Empresa: Esri
- Costo: 700 USD/Año

**Qué ofrece:**

* Análisis geográfico.

* Gestión de capas espaciales.

* Plugins para evaluación multicriterio.

**Diferencia con nuestro proyecto:**

* QGIS es una herramienta general de SIG que requiere conocimientos técnicos. Nuestro sistema propone un flujo más guiado y enfocado específicamente en la evaluación de granjas eólicas dentro de un contexto académico.

**QGIS**
- Empresa: Software libre y de codigo abierto
- Costo: 0 USD

**Qué ofrece:**

* Análisis geográfico.

* Gestión de capas espaciales.

* Plugins para evaluación multicriterio.

**Diferencia con nuestro proyecto:**

* Mientras QGIS es una plataforma flexible y general, nuestro sistema está diseñado como una herramienta especializada y simplificada para un caso de uso concreto.

**WindPRO**
- Empresa: EMD International
- Costo: 1800 USD/Año

**Qué ofrece:**

* Simulación técnica de parques eólicos.

* Cálculos avanzados de producción energética.

* Herramientas industriales.

**Diferencia con nuestro proyecto:**

WindPRO está diseñado para empresas del sector energético, pero sus licencias son muy caras, por lo que nuestro proyecto es mas atractivo al ser gratis.

## Non-Functional Requirements (NFR)

The quality attributes of the system are defined independently of any specific implementation technology:

| ID | Attribute | Description |
|----|-----------|-------------|
| NFR-01 | Usability | The prototype shall provide a clear and understandable interaction flow, allowing users to configure criteria and interpret results without requiring specialized GIS expertise. |
| NFR-02 | Performance | The system should execute geospatial processing and multicriteria evaluation efficiently enough to support interactive academic exploration. |
| NFR-03 | Traceability (XAI) | The system must record all criteria, weights, and parameters used in each analysis, providing explanations that justify the final suitability scores. |
| NFR-04 | Extensibility | The design should allow the conceptual integration of additional criteria, datasets, or evaluation methods in future academic iterations. |
| NFR-05 | Maintainability | The prototype should follow a modular and well-documented structure to facilitate updates or modifications by future development teams. |
| NFR-06 | Security | The system shall include basic access control mechanisms to prevent unauthorized modification of analysis configurations and results. |
| NFR-07 | Portability | The prototype should be deployable or executable across common academic computing environments without strict platform dependencies. |
| NFR-08 | Reproducibility | The system must generate consistent results when executed multiple times with identical input parameters and datasets. |
| NFR-09 | Scalability | The system architecture shall conceptually support an increased number of criteria or spatial units without altering the core analysis workflow. |
| NFR-10 | Availability | The prototype shall be available during scheduled evaluation and demonstration periods within the academic context. |

---

## Functional Requirements (FR)

This section describes the core functionalities that the **DSS Prototype** must provide in order to support the identification of suitable areas for wind farm installation using the **Analytic Hierarchy Process (AHP)**.

| ID | Functional Requirement | Description |
|----|------------------------|-------------|
| FR-01 | Project Creation | The system shall allow users to create and manage analysis projects that define a specific study area and evaluation context. |
| FR-02 | Criteria Definition | The system shall allow users to define evaluation criteria (e.g., wind potential, environmental constraints, infrastructure proximity). |
| FR-03 | Pairwise Criteria Comparison | The system shall allow users to define pairwise comparisons between criteria according to the AHP methodology. |
| FR-04 | Geospatial Area Selection | The system shall allow users to define or select a geographic area of interest for regional analysis. |
| FR-05 | H3 Spatial Discretization | The system shall discretize the selected geographic area into H3 hexagonal spatial units for spatial consistency. |
| FR-06 | AHP Execution | The system shall execute the Analytic Hierarchy Process (AHP) to derive normalized criteria weights and evaluate suitability. |
| FR-07 | Suitability Scoring | The system shall compute a suitability score for each H3 spatial unit based on AHP-derived weights. |
| FR-08 | Suitability Classification | The system shall classify spatial units into qualitative suitability levels (e.g., suitable, moderately suitable, not suitable). |
| FR-09 | Result Presentation | The system shall present analysis results in a clear and interpretable format suitable for academic evaluation. |
| FR-10 | AHP Traceability | The system shall store pairwise comparison matrices, derived weights, and consistency ratios to support result transparency and reproducibility. |

---


# Sección 4.Diseño de la Arquitectura

## Alcance del MVP

El Producto Mínimo Viable (MVP) del sistema se centrará en **apoyar el análisis preliminar de idoneidad territorial para la instalación de parques eólicos**, permitiendo a los usuarios identificar zonas potenciales de forma rápida y con un soporte sólido.

El MVP incluirá las siguientes funcionalidades:

- Creación y gestión de proyectos de evaluación de energía eólica.
- Definición de un área geográfica de estudio.
- Selección de un conjunto limitado de criterios técnicos, ambientales y territoriales predefinidos.
- Asignación de la importancia de los criterios mediante el **Proceso Analítico Jerárquico (PAJ)** mediante comparaciones por pares.
- Ejecución del análisis de idoneidad sobre un territorio discretizado en celdas hexagonales mediante el índice H3.
- Visualización de resultados mediante representaciones espaciales y clasificación de áreas en niveles de idoneidad (óptima, moderada y no idónea).
- Acceso a los resultados y explicaciones básicas sobre la contribución de los criterios a la puntuación final.

El MVP **no incluye** en esta fase:
- Integración con sensores en tiempo real ni fuentes de datos en tiempo real. - Cálculos avanzados de producción energética o simulaciones de rendimiento.
- Optimización automática de la ubicación de aerogeneradores.
- Integración con sistemas externos gubernamentales o energéticos.
- Análisis económico o financiero de proyectos de energía eólica.

Este alcance permite validar el valor del sistema como herramienta de apoyo a la toma de decisiones para la selección preliminar del emplazamiento de un parque eólico.

---

## Dimensiones del sistema

Las siguientes métricas definen la escala y la capacidad previstas del prototipo durante su fase de evaluación:

- **Concurrencia de usuarios**

El prototipo está diseñado para soportar **de 1 a 5 sesiones de análisis simultáneas**, pensadas para flujos de trabajo de investigación individuales y escenarios de evaluación académica en grupos pequeños.

- **Tiempo de respuesta de procesamiento**

La ejecución del **Proceso de Jerarquía Analítica (AHP)** debería proporcionar resultados en **menos de 5 segundos** para un estudio regional estándar, lo que garantiza una experiencia exploratoria fluida durante las demostraciones.

- **Volumen de Datos Geoespaciales**
El sistema está optimizado para procesar conjuntos de datos discretizados en **miles de celdas hexagonales H3** con una resolución espacial media, adecuada para el análisis regional. En la fase de prototipo, el alcance geográfico se limita a regiones piloto seleccionadas.

- **Frecuencia de Solicitud**
El sistema opera con un **modelo de ejecución bajo demanda**. Los análisis son activados explícitamente por el usuario y no forman parte del procesamiento continuo o en tiempo real.

- **Alcance Operacional**
El sistema es un **Sistema de Soporte de Decisiones (DSS)** diseñado para la investigación académica, la validación metodológica y la exploración preliminar de la idoneidad del emplazamiento. Funciona como una prueba de concepto para el análisis de la ubicación de la energía eólica.

---

## Modelado de Dominio

El modelado de dominio describe las principales entidades que componen el sistema de soporte de decisiones para identificar áreas óptimas para la instalación de parques eólicos, así como las relaciones entre ellas. El modelo representa el flujo de trabajo completo del análisis, desde la gestión del proyecto hasta la generación y explicación de los resultados.

### Entidades Principales

- **Usuario**
Representa a los usuarios del sistema. Un usuario puede crear y gestionar múltiples proyectos de análisis de energía eólica y tiene un rol específico dentro de la plataforma.

- **Proyecto**
Corresponde a una evaluación de idoneidad específica de un parque eólico. Un proyecto agrupa la información general del análisis, el área de estudio y las configuraciones de criterios necesarias para su ejecución.

- **Criterio**
Define los factores utilizados para evaluar la idoneidad de un área, como la velocidad del viento, las restricciones ambientales o la proximidad a la infraestructura eléctrica. Los criterios se pueden reutilizar en diferentes proyectos.

- **Configuración_del_Modelo**
Entidad intermedia que relaciona un proyecto con sus criterios asociados, almacenando los **valores de comparación por pares** requeridos por el Proceso de Jerarquía Analítica (AHP) para derivar las ponderaciones de los criterios.

- **Ejecución_del_Análisis**
Representa la ejecución de un análisis multicriterio basado en AHP para un proyecto determinado. Almacena información como la fecha de ejecución, el método utilizado y la versión del algoritmo.

- **Celda_H3**
Representa la discretización espacial del territorio mediante celdas hexagonales basadas en el índice H3. Cada celda corresponde a la unidad geográfica mínima de análisis.

- **Resultado_Idoneidad**
Almacena los resultados del análisis para cada celda H3, incluyendo la puntuación general obtenida y la clasificación final de idoneidad (óptima, moderada o no idónea).

- **Explicabilidad_XAI**
Registra la contribución de cada criterio al resultado final de idoneidad, proporcionando una justificación técnica que facilita la trazabilidad y la comprensión del proceso de toma de decisiones.

### Relaciones de Dominio

- Un **Usuario** puede gestionar uno o más **Proyectos**.
- Un **Proyecto** puede tener múltiples configuraciones de criterios mediante **Configuración_Modelo**.
- Un **Proyecto** puede ejecutarse varias veces mediante diferentes instancias de **Ejecución_Análisis**.
- Cada **Ejecución_de_Análisis** genera múltiples **Resultados_de_Idoneidad**, uno para cada **Celda_H3** evaluada.
- Cada **Resultado_de_Idoneidad** puede asociarse con múltiples registros de **Explicabilidad_XAI** que detallan la contribución individual de los criterios.

<img width="884" height="943" alt="Prototipoeolico-2026-02-09_18-49" src="https://github.com/user-attachments/assets/2e60a5aa-eaf4-4a7e-a130-00786ede66d1" />




# Sección 5. Diseño de Interfaces

Mockup: Las variables son de muestra, al igual que los hexágonos son una simulación del sistema de indexación h3

<img width="1916" height="839" alt="image" src="https://github.com/user-attachments/assets/789f4b3b-b836-4072-88e6-f3a3a9f65aa9" />

[Mockup.Prototipo.html](https://github.com/user-attachments/files/25216278/Mockup.Prototipo.html)
