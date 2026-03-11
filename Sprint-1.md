# Caso de negocio

## Sección 1. Descripción del Negocio

### Descripción del negocio

El proyecto consiste en el desarrollo de un **software de apoyo a la toma de decisiones** para la identificación de zonas potenciales para la instalación de parques eólicos en Colombia.

La herramienta integra **datos geográficos, ambientales y meteorológicos** y aplica un **modelo de análisis multicriterio (MCDA)** para evaluar la idoneidad de distintas áreas del territorio.

El sistema divide el territorio en **celdas hexagonales utilizando el sistema H3**, calcula variables relevantes para cada zona y genera un **puntaje de idoneidad** que permite identificar las ubicaciones con mayor potencial para proyectos de energía eólica.

La solución busca **reducir la complejidad del análisis territorial**, proporcionando recomendaciones basadas en datos y visualizaciones geográficas.

---

### Misión

Desarrollar una herramienta tecnológica que facilite la **evaluación objetiva de ubicaciones para proyectos eólicos**, integrando análisis geoespacial, modelos multicriterio y visualización de datos para apoyar la toma de decisiones en el sector energético.

---

### Visión

Convertirse en una plataforma de análisis geoespacial que permita **identificar de forma eficiente zonas óptimas para energías renovables**, contribuyendo al desarrollo sostenible y a la planificación estratégica de infraestructura energética.

---

# Sección 2. Análisis del Mercado

## Investigación de mercado

El crecimiento de las **energías renovables**, especialmente la energía eólica, ha incrementado la necesidad de herramientas que permitan evaluar la viabilidad de proyectos energéticos desde etapas tempranas.

Las decisiones relacionadas con la ubicación de parques eólicos requieren considerar múltiples factores como:

- velocidad del viento  
- topografía  
- proximidad a infraestructura eléctrica  
- restricciones ambientales  
- accesibilidad territorial  

Actualmente, gran parte de estos análisis se realizan mediante **herramientas GIS especializadas o estudios técnicos complejos**, lo que puede implicar altos costos y tiempos prolongados de análisis.

Una plataforma que integre **análisis multicriterio automatizado y visualización geográfica** puede facilitar la identificación preliminar de zonas adecuadas, reduciendo el esfuerzo necesario para estudios iniciales.

---

## Segmentación del mercado

El sistema está dirigido a organizaciones que requieren **evaluar territorios para proyectos de energía renovable**, entre ellas:

- Empresas del sector energético  
- Consultoras de planificación territorial  
- Instituciones gubernamentales  
- Centros de investigación  
- Universidades  

Estos usuarios necesitan herramientas que permitan **analizar múltiples variables espaciales de forma integrada y visual**.

---

## Clientes objetivo

Los principales clientes objetivo del sistema son:

- **Empresas de energía renovable** interesadas en identificar ubicaciones potenciales para nuevos proyectos eólicos.
- **Consultoras ambientales y energéticas** que realizan estudios de viabilidad territorial.
- **Instituciones gubernamentales** encargadas de la planificación energética y territorial.
- **Investigadores y universidades** que desarrollan estudios sobre energías renovables y planificación territorial.

Estos usuarios buscan **herramientas que reduzcan la complejidad del análisis espacial y permitan tomar decisiones informadas basadas en datos**.

---

# Sección 3. Producto o Servicio

## Descripción del Producto / Servicio

El producto propuesto es una **plataforma de análisis geoespacial para la evaluación de idoneidad de ubicaciones para parques eólicos**.

El sistema realiza un proceso automatizado que incluye:

1. División del territorio en **celdas hexagonales (H3)**.  
2. Cálculo de **características espaciales y ambientales** para cada celda.  
3. **Normalización de criterios** para permitir su comparación.  
4. Obtención de **pesos de importancia mediante modelos de aprendizaje automático (Random Forest)**.  
5. Aplicación de un **modelo multicriterio (Weighted Linear Combination)** para calcular el puntaje de idoneidad.  
6. Generación de **rankings de zonas candidatas**.  
7. Visualización de resultados mediante **mapas interactivos y reportes**.

El sistema también incluye **análisis de sensibilidad y explicabilidad del modelo**, lo que permite comprender qué variables influyen más en la selección de las zonas.

---

## Propuesta de Valor

La propuesta de valor del sistema consiste en proporcionar una herramienta que:

- Integra múltiples **fuentes de datos geográficos y ambientales** en un solo análisis.  
- Automatiza el proceso de **evaluación multicriterio para selección de ubicaciones**.  
- Genera **recomendaciones basadas en datos y modelos analíticos**.  
- Presenta resultados mediante **visualizaciones geográficas fáciles de interpretar**.  
- Permite **analizar la influencia de cada criterio en los resultados** mediante técnicas de explicabilidad.

Esto permite **reducir el tiempo y la complejidad de los análisis preliminares de localización para proyectos eólicos**, facilitando la toma de decisiones estratégicas.