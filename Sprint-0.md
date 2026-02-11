# Sección 1. Generalidades del Proyecto.

## Descripción del problema y su solución software

El sector de investigación de la Universidad EAFIT, requiere un software que le permita identificar de manera eficiente las zonas más adecuadas para la instalación de granjas eólicas en el país. En este momento, el análisis de ubicación se realiza mediante investigaciones y consultas dispersas de información geográfica y meteorológica, lo cual implica mucho tiempo de análisis y riesgo de tomar decisiones poco óptimas.

Por ello, el cliente necesita un sistema que integre información relevante como características del terreno, restricciones ambientales y cercanía a redes eléctricas, y que procese estos datos mediante algoritmos para generar recomendaciones claras y visuales sobre las mejores ubicaciones posibles. Sumándole a esto que los resultados puedan visualizarse en mapas interactivos y gráficos que faciliten la toma de decisiones técnicas y estratégicas.

## Personas y roles del proyecto

| Foto | Nombre | Correo | Rol |
|------|--------|--------|------|
| <img src="https://github.com/user-attachments/assets/6b239fa6-cf9f-4e26-8464-51687debf205" width="100"> | Emmanuel Alvarez | ealvarezc1@eafit.edu.co | Scrum Master |
| <img src="https://github.com/user-attachments/assets/79cfe15d-4ce6-4a49-9b8a-830a9528ef6b" width="100"> | Mateo Sepúlveda | msepulvede@eafit.edu.co | Backend |
|<img src="https://github.com/user-attachments/assets/175a282b-e018-48f3-9833-96da0ecef776" width="100">  | Erick Guerrero | eeguerrerr@eafit.edu.co | Backend |
| <img src="https://github.com/user-attachments/assets/8a7b59c8-9765-4bf2-9a58-aa572ffff400" width="100"> | Fabian Buritica | faburiticc@eafit.edu.co | Frontend |
| <img src="https://github.com/user-attachments/assets/36591e7f-d225-42b8-b5a0-4b6cb96c3202" width="100"> | Andres Toro | aftoroo@eafit.edu.co | Frontend |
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

---

## Requisitos Funcionales (RF)

Esta sección describe las funcionalidades principales que el **Prototipo DSS** debe proporcionar para apoyar la identificación de áreas adecuadas para la instalación de parques eólicos utilizando el **Proceso Analítico Jerárquico (AHP)**.

| ID | Requisito Funcional | Descripción |
|----|---------------------|-------------|
| RF-01 | Creación de Proyecto | El sistema deberá permitir a los usuarios crear y gestionar proyectos de análisis que definan un área de estudio específica y un contexto de evaluación. |
| RF-02 | Definición de Criterios | El sistema deberá permitir a los usuarios definir criterios de evaluación (por ejemplo, potencial eólico, restricciones ambientales, proximidad a infraestructura). |
| RF-03 | Comparación por Pares de Criterios | El sistema deberá permitir a los usuarios definir comparaciones por pares entre criterios de acuerdo con la metodología AHP. |
| RF-04 | Selección de Área Geoespacial | El sistema deberá permitir a los usuarios definir o seleccionar un área geográfica de interés para el análisis regional. |
| RF-05 | Discretización Espacial H3 | El sistema deberá discretizar el área geográfica seleccionada en unidades espaciales hexagonales H3 para mantener la consistencia espacial. |
| RF-06 | Ejecución del AHP | El sistema deberá ejecutar el Proceso Analítico Jerárquico (AHP) para derivar los pesos normalizados de los criterios y evaluar la idoneidad. |
| RF-07 | Cálculo de Puntaje de Idoneidad | El sistema deberá calcular un puntaje de idoneidad para cada unidad espacial H3 basado en los pesos derivados del AHP. |
| RF-08 | Clasificación de Idoneidad | El sistema deberá clasificar las unidades espaciales en niveles cualitativos de idoneidad (por ejemplo, adecuada, moderadamente adecuada, no adecuada). |
| RF-09 | Presentación de Resultados | El sistema deberá presentar los resultados del análisis en un formato claro e interpretable, adecuado para evaluación académica. |
| RF-10 | Trazabilidad del AHP | El sistema deberá almacenar las matrices de comparación por pares, los pesos derivados y los índices de consistencia para garantizar la transparencia y reproducibilidad de los resultados. |
---

# Sección 3. User Storing Mapping

Como sabíamos que el mapa nos iba a quedar demasiado grande, hicimos las user stories presencialmente y ya después con ayuda de un html hicimos el mapa, **para poder ver la descripción de cada historia, se tienen que poner el cursor sobre la historia**, adjuntamos imágenes del html donde se ven los Sprint y las historias para cada sprint:

<img width="1372" height="637" alt="image" src="https://github.com/user-attachments/assets/ffd21708-119e-4397-a23a-1bb26bb73f35" />

<img width="1370" height="818" alt="image" src="https://github.com/user-attachments/assets/a1ceafe0-9c80-4aef-bd0f-0e473b2e2a3d" />

### Html donde se pueden ver mejor el user story map:
[user-story-mapping.html](https://github.com/user-attachments/files/25239261/user-story-mapping.html)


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

## Requisitos No Funcionales (NFR)

Los atributos de calidad del sistema se definen independientemente de cualquier tecnología de implementación específica:


| ID | Atributo | Descripción |
| -- | -- | -- |
| NFR-01 | Usabilidad | El prototipo deberá proporcionar un flujo de interacción claro y comprensible, permitiendo a los usuarios configurar criterios e interpretar resultados sin requerir experiencia especializada en SIG. |
| NFR-02 | Rendimiento | El sistema debe ejecutar el procesamiento geoespacial y la evaluación multicriterio con suficiente eficiencia para apoyar la exploración académica interactiva. |
| NFR-03 | Trazabilidad (XAI) | El sistema debe registrar todos los criterios, pesos y parámetros utilizados en cada análisis, proporcionando explicaciones que justifiquen las puntuaciones finales de idoneidad. |
| NFR-04 | Extensibilidad | El diseño debe permitir la integración conceptual de criterios, conjuntos de datos o métodos de evaluación adicionales en futuras iteraciones académicas. |
| NFR-05 | Mantenibilidad | El prototipo debe seguir una estructura modular y bien documentada para facilitar actualizaciones o modificaciones por parte de futuros equipos de desarrollo. |
| NFR-06 | Seguridad | El sistema deberá incluir mecanismos básicos de control de acceso para prevenir modificaciones no autorizadas de las configuraciones y resultados del análisis. |
| NFR-07 | Portabilidad | El prototipo debe poder desplegarse o ejecutarse en entornos informáticos académicos comunes sin dependencias estrictas de plataforma. |
| NFR-08 | Reproducibilidad | El sistema debe generar resultados consistentes cuando se ejecute múltiples veces con parámetros de entrada y conjuntos de datos idénticos. |
| NFR-09 | Escalabilidad | La arquitectura del sistema deberá soportar conceptualmente un mayor número de criterios o unidades espaciales sin alterar el flujo de trabajo principal del análisis. |
| NFR-10 | Disponibilidad | El prototipo deberá estar disponible durante los períodos programados de evaluación y demostración dentro del contexto académico. |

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

## ARQUITECTURA DE COMPONENTES DEL SISTEMA

---

## 1. CAPA DE PRESENTACIÓN

### 1.1 Interface de Usuario (UI)
**Descripción:** Componente que proporciona la interfaz gráfica principal para interacción del usuario con el sistema.

**Funcionalidades:**
- Gestión de usuarios y autenticación
- Creación y edición de proyectos
- Configuración de criterios y jerarquías
- Ingreso de matrices de comparación pareada (Saaty)

**Tecnologías Propuestas:**
- **Framework:** React 18+ con TypeScript
- **UI Components:** Material-UI (MUI) v5 o Ant Design
- **State Management:** Redux Toolkit o Zustand
- **Form Management:** React Hook Form + Yup/Zod validation
- **HTTP Client:** Axios o React Query

**Interfaces:**
- Consume API REST del Gateway
- Comunica con el módulo de autenticación
- Interactúa con el Dashboard de Visualización

---

### 1.2 Dashboard de Visualización
**Descripción:** Componente especializado en la presentación de resultados de análisis mediante gráficos y reportes interactivos.

**Funcionalidades:**
- Visualización de pesos calculados por criterio
- Gráficos de consistencia y matrices AHP
- Reportes de resultados de idoneidad
- Dashboards personalizables por proyecto

**Tecnologías Propuestas:**
- **Gráficos:** Recharts, Chart.js o D3.js
- **Tablas Avanzadas:** AG-Grid o TanStack Table
- **Exportación:** jsPDF, ExcelJS
- **Framework Base:** React 18+

**Interfaces:**
- Consume API REST para datos de análisis
- Se integra con el Visualizador de Mapas
- Utiliza servicios de caché para optimización

---

### 1.3 Visualizador de Mapas H3
**Descripción:** Componente especializado en renderizar mapas interactivos con celdas hexagonales H3 y resultados geoespaciales.

**Funcionalidades:**
- Visualización de celdas H3 con codificación por color según idoneidad
- Mapas de calor de resultados
- Interacción con celdas (tooltips, detalles)
- Filtros espaciales y temporales

**Tecnologías Propuestas:**
- **Librería de Mapas:** Deck.gl (recomendado para H3) o Leaflet
- **H3 JavaScript:** h3-js (biblioteca oficial de Uber)
- **Base Maps:** Mapbox GL JS o OpenStreetMap
- **Framework:** React 18+ con react-map-gl

**Interfaces:**
- Consulta Almacén H3 Geoespacial
- Consume API para resultados de análisis
- Interactúa con servicios de geocodificación

---

## 2. CAPA DE APLICACIÓN

### 2.1 API REST Gateway
**Descripción:** Punto de entrada unificado para todas las peticiones del cliente. Gestiona enrutamiento, validación y orquestación de servicios.

**Funcionalidades:**
- Enrutamiento de peticiones
- Validación de esquemas de entrada
- Rate limiting y throttling
- Logging y monitoreo de peticiones
- Gestión de CORS

**Tecnologías Propuestas:**
- **Framework:** Node.js con Express.js o Fastify
- **Alternativa:** Python con FastAPI o Flask
- **Documentación:** Swagger/OpenAPI 3.0
- **Validación:** Joi (Node.js) o Pydantic (Python)
- **Autenticación:** JWT (JSON Web Tokens)

**Interfaces:**
- Recibe peticiones HTTP/HTTPS de la capa de presentación
- Comunica con todos los servicios de la capa de negocio
- Integra módulo de autenticación

---

### 2.2 Módulo de Autenticación
**Descripción:** Gestiona la seguridad, autenticación y autorización de usuarios.

**Funcionalidades:**
- Login/Logout de usuarios
- Gestión de sesiones
- Control de acceso basado en roles (RBAC)
- Recuperación de contraseñas
- Auditoría de accesos

**Tecnologías Propuestas:**
- **Autenticación:** JWT + Refresh Tokens
- **Encriptación:** bcrypt o Argon2
- **Framework:** Passport.js (Node.js) o Auth0
- **Cache de Sesiones:** Redis
- **Opcional:** OAuth 2.0, SSO

**Interfaces:**
- Consume Base de Datos Relacional
- Utiliza Cache Redis para tokens
- Provee middleware al API Gateway

---

### 2.3 Gestor de Proyectos
**Descripción:** Administra el ciclo de vida completo de proyectos de análisis multicriterio.

**Funcionalidades:**
- CRUD de proyectos
- Gestión de criterios y jerarquías
- Versionamiento de configuraciones
- Historial de análisis ejecutados
- Exportación de proyectos

**Tecnologías Propuestas:**
- **Backend:** Node.js/Express o Python/FastAPI
- **ORM:** Sequelize (Node.js) o SQLAlchemy (Python)
- **Validación:** Joi o Pydantic
- **Almacenamiento:** PostgreSQL

**Interfaces:**
- Expone endpoints REST al Gateway
- Persiste datos en Base de Datos Relacional
- Comunica con Motor AHP para ejecuciones

---

## 3. CAPA DE LÓGICA DE NEGOCIO

### 3.1 Motor AHP - Análisis Multicriterio
**Descripción:** Núcleo del sistema que implementa el proceso analítico jerárquico (AHP) y coordina el análisis multicriterio.

**Funcionalidades:**
- Construcción de jerarquía de criterios
- Procesamiento de matrices de comparación pareada
- Cálculo de vectores propios (eigenvectors)
- Síntesis de prioridades
- Generación de rankings de alternativas

**Tecnologías Propuestas:**
- **Lenguaje:** Python 3.10+
- **Librerías Matemáticas:** NumPy, SciPy
- **AHP Libraries:** pyAHP o implementación custom
- **Framework:** FastAPI para microservicio
- **Procesamiento:** Pandas para manejo de datos

**Interfaces:**
- Recibe peticiones del API Gateway
- Utiliza Calculador de Pesos
- Invoca Validador de Consistencia
- Comunica con Procesador H3
- Persiste resultados en BD

---

### 3.2 Calculador de Pesos
**Descripción:** Componente especializado en el cálculo de pesos y prioridades de criterios.

**Funcionalidades:**
- Cálculo de pesos locales por nivel jerárquico
- Cálculo de pesos globales
- Normalización de vectores
- Agregación de pesos en estructuras jerárquicas

**Tecnologías Propuestas:**
- **Lenguaje:** Python 3.10+
- **Computación Numérica:** NumPy, SciPy
- **Optimización:** scipy.optimize
- **Testing:** pytest para validación de algoritmos

**Interfaces:**
- Invocado por Motor AHP
- Lee matrices desde BD
- Persiste pesos calculados
- Notifica al Servicio de Ponderación

---

### 3.3 Validador de Consistencia
**Descripción:** Valida la coherencia lógica de las comparaciones pareadas mediante el Ratio de Consistencia (CR).

**Funcionalidades:**
- Cálculo del Índice de Consistencia (CI)
- Cálculo del Ratio de Consistencia (CR)
- Validación contra umbral (CR < 0.10)
- Identificación de inconsistencias críticas
- Sugerencias de ajuste

**Tecnologías Propuestas:**
- **Lenguaje:** Python 3.10+
- **Álgebra Lineal:** NumPy, SciPy
- **Análisis:** Pandas
- **Validación:** Implementación de algoritmos AHP estándar

**Interfaces:**
- Invocado por Motor AHP
- Accede a matrices AHP desde BD
- Retorna métricas de consistencia
- Puede bloquear ejecuciones inconsistentes

---

### 3.4 Motor de Explicabilidad XAI
**Descripción:** Genera explicaciones interpretables sobre cómo cada criterio contribuyó al resultado final.

**Funcionalidades:**
- Cálculo de contribuciones por criterio
- Análisis de sensibilidad
- Generación de explicaciones en lenguaje natural
- Visualización de importancia de características
- Trazabilidad de decisiones

**Tecnologías Propuestas:**
- **Lenguaje:** Python 3.10+
- **XAI Libraries:** SHAP, LIME (si hay ML), o custom
- **Análisis:** Pandas, NumPy
- **NLG:** Templates o LLM APIs para explicaciones textuales
- **Framework:** FastAPI

**Interfaces:**
- Recibe resultados del Motor AHP
- Accede a pesos y criterios desde BD
- Genera registros de explicabilidad
- Provee datos al Dashboard

---

### 3.5 Servicio de Ponderación
**Descripción:** Aplica los pesos calculados a las alternativas geoespaciales para generar puntuaciones finales.

**Funcionalidades:**
- Ponderación lineal de criterios
- Agregación de puntuaciones
- Normalización de resultados
- Clasificación de idoneidad
- Ranking de celdas H3

**Tecnologías Propuestas:**
- **Lenguaje:** Python 3.10+
- **Procesamiento:** Pandas, NumPy
- **Paralelización:** Dask o multiprocessing para grandes volúmenes
- **Framework:** FastAPI

**Interfaces:**
- Recibe pesos del Calculador de Pesos
- Obtiene datos espaciales del Procesador H3
- Genera Resultados de Idoneidad
- Persiste en BD

---

## 4. CAPA DE PROCESAMIENTO GEOESPACIAL

### 4.1 Procesador H3
**Descripción:** Componente central para operaciones con el sistema de indexación espacial hexagonal H3 de Uber.

**Funcionalidades:**
- Conversión de coordenadas a índices H3
- Agregación espacial multinivel
- Operaciones de vecindad (k-ring, hex-ring)
- Gestión de resoluciones H3 (0-15)
- Compactación de celdas

**Tecnologías Propuestas:**
- **Lenguaje:** Python 3.10+
- **Librería H3:** h3-py (binding oficial)
- **Geoespacial:** GeoPandas, Shapely
- **Performance:** NumPy para operaciones vectorizadas
- **Framework:** FastAPI

**Interfaces:**
- Invocado por Motor AHP
- Comunica con Calculador Geoespacial
- Consume Servicios Externos (elevación, geocoding)
- Persiste en Almacén H3

---

### 4.2 Calculador Geoespacial
**Descripción:** Realiza cálculos geométricos y analíticos sobre geometrías espaciales.

**Funcionalidades:**
- Cálculo de distancias (Haversine, Vincenty)
- Análisis de proximidad
- Operaciones de buffer y área de influencia
- Intersecciones espaciales
- Transformaciones de coordenadas

**Tecnologías Propuestas:**
- **Lenguaje:** Python 3.10+
- **Geoespacial:** GeoPandas, Shapely, Fiona
- **Proyecciones:** pyproj
- **Cálculos:** NumPy, SciPy
- **Opcional:** PostGIS para operaciones complejas

**Interfaces:**
- Invocado por Procesador H3
- Accede a geometrías del Almacén H3
- Retorna métricas espaciales
- Puede consultar servicios de elevación

---

### 4.3 Agregador Espacial
**Descripción:** Consolida y agrega datos de múltiples celdas H3 a diferentes niveles de resolución.

**Funcionalidades:**
- Agregación jerárquica de celdas H3
- Estadísticas espaciales (media, suma, max, min)
- Resampleo espacial
- Compactación y descompactación H3
- Generación de hot spots

**Tecnologías Propuestas:**
- **Lenguaje:** Python 3.10+
- **Procesamiento:** Pandas, GeoPandas
- **H3:** h3-py
- **Estadística:** NumPy, SciPy
- **Paralelización:** Dask para grandes volúmenes

**Interfaces:**
- Colabora con Procesador H3
- Lee/escribe en Almacén H3
- Retorna datos agregados al Motor AHP
- Puede alimentar al Dashboard

---

## 5. CAPA DE DATOS

### 5.1 Base de Datos Relacional
**Descripción:** Almacenamiento principal estructurado para entidades del negocio.

**Esquema:** 
- Tablas: Usuario, Proyecto, Criterio, Análisis_Ejecución, Peso_Criterio_Calculado, Matriz_Comparación_AHP, Explicabilidad_XAI, Resultado_Idoneidad

**Tecnologías Propuestas:**
- **RDBMS:** PostgreSQL 15+ (recomendado) o MySQL 8+
- **Extensión Geoespacial:** PostGIS (para queries espaciales avanzadas)
- **ORM:** Sequelize, SQLAlchemy, o Prisma
- **Migraciones:** Alembic, Sequelize CLI, o Liquibase
- **Backup:** pg_dump, Barman

**Características:**
- Índices en claves foráneas y campos de búsqueda frecuente
- Constraints de integridad referencial
- Triggers para auditoría
- Particionamiento por proyecto o fecha (opcional)

---

### 5.2 Cache Redis
**Descripción:** Sistema de caché en memoria para optimización de rendimiento.

**Funcionalidades:**
- Caché de sesiones de usuario
- Caché de resultados de análisis frecuentes
- Caché de tokens JWT
- Rate limiting
- Pub/Sub para notificaciones en tiempo real

**Tecnologías Propuestas:**
- **Sistema:** Redis 7+ o Redis Stack
- **Cliente Node.js:** ioredis o node-redis
- **Cliente Python:** redis-py
- **Gestión:** Redis Commander o RedisInsight
- **Opcional:** Redis Cluster para alta disponibilidad

**Configuración:**
- TTL configurable por tipo de dato
- Políticas de evicción (LRU)
- Persistencia opcional (RDB/AOF)

---

### 5.3 Almacén H3 Geoespacial
**Descripción:** Base de datos optimizada para almacenar y consultar índices H3 y datos geoespaciales.

**Funcionalidades:**
- Almacenamiento de celdas H3 con atributos
- Índices espaciales optimizados
- Queries espaciales rápidas
- Manejo de múltiples resoluciones H3
- Metadatos geográficos (región, elevación)

**Tecnologías Propuestas:**
**Opción 1 - PostgreSQL + PostGIS:**
- PostgreSQL 15+ con extensión PostGIS 3+
- Índices GiST/BRIN para geometrías
- Tabla específica: Celda_H3

**Opción 2 - Base de Datos Especializada:**
- **TimescaleDB:** Para series temporales de datos espaciales
- **MongoDB:** Con índices geoespaciales 2dsphere
- **ClickHouse:** Para analytics de alto volumen

**Recomendación:** PostgreSQL + PostGIS por:
- Integración nativa con H3 mediante extensiones
- Soporte robusto de geometrías
- Queries SQL estándar
- Transacciones ACID

---

## 6. SERVICIOS EXTERNOS

### 6.1 Servicio de Geocodificación
**Descripción:** Convierte direcciones o nombres de lugares a coordenadas geográficas y viceversa.

**Funcionalidades:**
- Geocodificación directa (dirección → coordenadas)
- Geocodificación inversa (coordenadas → dirección)
- Búsqueda de lugares
- Autocompletado de direcciones

**Tecnologías Propuestas:**
**APIs Comerciales:**
- Google Maps Geocoding API
- Mapbox Geocoding API
- Here Geocoding API

**Alternativas Open Source:**
- Nominatim (OpenStreetMap)
- Pelias (autohosteado)
- Photon

**Recomendación:** 
- Mapbox (balance costo/calidad) o Google Maps (máxima precisión)
- Nominatim como respaldo gratuito

---

### 6.2 Servicio de Elevación
**Descripción:** Proporciona datos de elevación (altura sobre el nivel del mar) para coordenadas geográficas.

**Funcionalidades:**
- Consulta de elevación por coordenada
- Batch queries para múltiples puntos
- Perfiles de elevación para rutas
- Resolución de datos variable (SRTM, ASTER)

**Tecnologías Propuestas:**
**APIs Comerciales:**
- Google Maps Elevation API
- Mapbox Tilequery API

**Alternativas Open Source:**
- Open-Elevation (autohosteado)
- SRTM datasets descargables (90m, 30m, 10m)
- Mapzen Terrain Tiles

**Recomendación:**
- Open-Elevation con datasets SRTM para autonomía
- Google/Mapbox como respaldo para mayor precisión

---

## 7. COMPONENTES TRANSVERSALES

### 7.1 Logger y Monitoreo
**Tecnologías:**
- **Logging:** Winston (Node.js), Loguru (Python)
- **Agregación:** ELK Stack (Elasticsearch, Logstash, Kibana)
- **APM:** New Relic, Datadog, o Prometheus + Grafana
- **Trazabilidad:** OpenTelemetry, Jaeger

---

### 7.2 Message Queue (Opcional)
**Descripción:** Para procesamiento asíncrono de análisis complejos.

**Tecnologías:**
- RabbitMQ o Apache Kafka
- Celery (Python) para workers
- Bull/BullMQ (Node.js)

---

### 7.3 File Storage
**Descripción:** Almacenamiento de archivos exportados, importados, o recursos.

**Tecnologías:**
- Amazon S3, Google Cloud Storage, MinIO
- Sistema de archivos local con nginx para desarrollo

---

## RESUMEN DE STACK TECNOLÓGICO RECOMENDADO

### Frontend
- React 18 + TypeScript
- Material-UI o Ant Design
- Deck.gl + Mapbox para visualización H3
- Redux Toolkit
- React Query

### Backend
- **API Gateway:** Node.js + Express o Python + FastAPI
- **Servicios de Negocio:** Python 3.10+ con FastAPI
- **Autenticación:** JWT + Redis

### Datos
- **RDBMS:** PostgreSQL 15 + PostGIS
- **Cache:** Redis 7
- **ORM:** SQLAlchemy (Python) o Prisma (Node.js)

### Geoespacial
- h3-py (Python H3)
- GeoPandas, Shapely
- PostGIS

### Cálculo Científico
- NumPy, SciPy, Pandas
- pyAHP o implementación custom

### DevOps
- Docker + Docker Compose
- CI/CD: GitHub Actions o GitLab CI
- Monitoreo: Prometheus + Grafana
- Logs: ELK Stack

---

## PATRONES ARQUITECTÓNICOS APLICADOS

1. **Arquitectura en Capas:** Separación clara de responsabilidades
2. **Microservicios:** Componentes independientes y escalables
3. **API Gateway Pattern:** Punto de entrada único
4. **Repository Pattern:** Abstracción de acceso a datos
5. **Cache-Aside Pattern:** Optimización de consultas frecuentes
6. **Service Layer Pattern:** Lógica de negocio encapsulada
7. **Hexagonal Architecture:** Independencia de frameworks externos

---

## CONSIDERACIONES DE ESCALABILIDAD

1. **Horizontal:** Servicios sin estado, load balancing
2. **Vertical:** Optimización de queries, índices estratégicos
3. **Cache:** Multinivel (navegador, Redis, DB)
4. **Async Processing:** Colas para análisis pesados
5. **CDN:** Para assets estáticos
6. **Database Sharding:** Si volumen de proyectos crece significativamente

---

## SEGURIDAD

1. **Autenticación:** JWT con refresh tokens
2. **Autorización:** RBAC a nivel de API
3. **Encriptación:** HTTPS/TLS, bcrypt para passwords
4. **SQL Injection:** ORM parameterizado
5. **XSS/CSRF:** Sanitización, tokens CSRF
6. **Rate Limiting:** Por IP/usuario en API Gateway
7. **Secrets Management:** Variables de entorno, Vault

---

## Diagrama de componentes del sistema:

<img width="2319" height="1114" alt="diagrama_componentes" src="https://github.com/user-attachments/assets/ffa50719-f05d-4f4a-849c-9261478c51bf" />


# Sección 5. Diseño de Interfaces

Mockup: Las variables son de muestra, al igual que los hexágonos son una simulación del sistema de indexación h3

<img width="1916" height="839" alt="image" src="https://github.com/user-attachments/assets/789f4b3b-b836-4072-88e6-f3a3a9f65aa9" />

[Mockup.Prototipo.html](https://github.com/user-attachments/files/25216278/Mockup.Prototipo.html)
