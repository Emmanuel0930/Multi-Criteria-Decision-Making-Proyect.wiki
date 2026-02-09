## Modelado del Dominio

El modelado del dominio describe las principales entidades que componen el sistema de apoyo a la toma de decisiones para la identificación de zonas óptimas para la instalación de granjas eólicas, así como las relaciones entre ellas. El modelo busca representar de forma estructurada el flujo completo del análisis, desde la gestión de proyectos hasta la generación y explicación de los resultados.

### Entidades Principales

- **Usuario**: Representa a los usuarios del sistema. Un usuario puede crear y gestionar múltiples proyectos de análisis eólico, y cumple un rol específico dentro de la plataforma.

- **Proyecto**: Corresponde a una evaluación específica de idoneidad para granjas eólicas. Un proyecto agrupa la información general del análisis, el área de estudio y las configuraciones de criterios necesarias para su ejecución.

- **Criterio**: Define los factores utilizados para evaluar la idoneidad de un área, tales como velocidad del viento, restricciones ambientales o cercanía a infraestructuras eléctricas. Los criterios son reutilizables entre distintos proyectos.

- **Configuración_Modelo**: Entidad intermedia que relaciona un proyecto con sus criterios asociados, permitiendo asignar un peso específico a cada criterio según su importancia en el análisis multicriterio.

- **Análisis_Ejecución**: Representa la ejecución de un análisis multicriterio para un proyecto determinado. Registra información como la fecha de ejecución, el método de ponderación utilizado y la versión del algoritmo aplicado.

- **Celda_H3**: Representa la discretización espacial del territorio mediante celdas hexagonales basadas en el índice H3. Cada celda corresponde a una unidad mínima de análisis geográfico.

- **Resultado_Idoneidad**: Almacena los resultados del análisis para cada celda H3, incluyendo el puntaje global obtenido y la clasificación final de la idoneidad (óptima, moderada o no apta).

- **Explicabilidad_XAI**: Permite registrar la contribución de cada criterio al resultado final de idoneidad, proporcionando una justificación técnica que facilita la trazabilidad y la comprensión del proceso de decisión.

### Relaciones del Dominio

- Un **Usuario** puede gestionar uno o varios **Proyectos**.
- Un **Proyecto** puede tener múltiples configuraciones de criterios a través de **Configuración_Modelo**.
- Un **Proyecto** puede ser ejecutado múltiples veces mediante diferentes instancias de **Análisis_Ejecución**.
- Cada **Análisis_Ejecución** genera múltiples **Resultados_Idoneidad**, uno por cada **Celda_H3** evaluada.
- Cada **Resultado_Idoneidad** puede estar asociado a múltiples registros de **Explicabilidad_XAI**, que detallan la contribución individual de los criterios.

Este modelo de dominio permite una clara separación de responsabilidades, facilita la trazabilidad de los análisis realizados y soporta la extensibilidad del sistema para incorporar nuevos criterios, métodos de análisis y mecanismos de explicación de resultados.

<img width="937" height="600" alt="image" src="https://github.com/user-attachments/assets/0d40a3c5-e101-4cee-b18f-3a815518679b" />
