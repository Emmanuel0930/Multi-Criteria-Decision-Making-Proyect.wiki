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

# Caso de Prueba CP-01
**Historia de Usuario asociada:** HU-01 – Ejecutar pipeline completo de análisis

## Descripción
Verificar que el sistema ejecute correctamente todo el pipeline del análisis de idoneidad para parques eólicos en Colombia, desde la generación de la grilla hexagonal hasta la generación de los resultados finales y visualizaciones.

---

## Criterios de aceptación

**Dado** que el sistema cuenta con los datos necesarios para el análisis.

**Cuando** se ejecuta el comando:

```bash
python main.py
```

**Entonces** el sistema debe ejecutar correctamente todas las etapas del pipeline:

1. Generar la grilla hexagonal de Colombia  
2. Calcular las características espaciales de cada celda  
3. Normalizar los criterios  
4. Entrenar el modelo Random Forest  
5. Calcular el puntaje de idoneidad (MCDA)  
6. Generar el ranking de ubicaciones  
7. Calcular explicaciones del modelo (SHAP)  
8. Ejecutar análisis de sensibilidad  
9. Generar mapas y archivos de salida  

---

## Evidencia de ejecución

### Ejecución del pipeline

<img width="1600" height="867" alt="image" src="https://github.com/user-attachments/assets/33eab360-d82d-4b68-8635-08e402919944" />
<img width="1600" height="867" alt="image" src="https://github.com/user-attachments/assets/cf2f6b12-10f9-46a1-ad8f-e7fd4ca135f9" />
<img width="1600" height="867" alt="image" src="https://github.com/user-attachments/assets/ee35ac7c-4131-46f7-99af-ea71fd0fb7aa" />
<img width="1600" height="867" alt="image" src="https://github.com/user-attachments/assets/699260c9-7be7-4d1e-a7ed-85284f47eb6a" />


En la consola se observa la ejecución secuencial de los pasos del pipeline:

```text
STEP 1 – Generating H3 hexagonal grid
STEP 2 – Engineering spatial features
STEP 3 – Normalising criteria to [0, 1]
STEP 4 – Training Random Forest to derive criterion weights
STEP 5 – Computing WLC suitability scores
STEP 6 – Ranking candidate locations
STEP 7 – Computing SHAP-like explanations
STEP 8 – Sensitivity analysis
STEP 9 – Generating visualisations and exporting results
```

---

### Ranking de ubicaciones generadas

El sistema genera un ranking de las mejores ubicaciones para instalar parques eólicos según el puntaje de idoneidad calculado.

---

### Archivos generados por el sistema

El sistema genera automáticamente varios archivos de salida, por ejemplo:

- `suitability_scores.csv`
- `suitability_scores.geojson`
- `map_interactive.html`
- `map_static.png`
- `summary_report.txt`
- gráficos de análisis de sensibilidad y explicabilidad

---

## Resultado de la prueba

La prueba fue **exitosa**, ya que el sistema ejecutó correctamente todas las etapas del pipeline y generó los resultados esperados.

---

## Conexión HU – CP – Resultado

| Historia de Usuario | Caso de Prueba | Resultado |
|---------------------|---------------|-----------|
| HU-01 – Ejecutar pipeline completo | CP-01 – Ejecución del pipeline | Aprobado |

# Caso de Prueba CP-02
**Historia de Usuario asociada:** HU-14 – Calcular Pesos Normalizados

## Descripción
Verificar que el sistema entrene correctamente el modelo Random Forest y genere los pesos de importancia para cada criterio utilizado en el análisis multicriterio.

---

## Criterios de aceptación

**Dado** que el sistema ya generó las características espaciales y las normalizó en una escala de 0 a 1.

**Cuando** el pipeline ejecuta el paso:

```text
STEP 4 – Training Random Forest to derive criterion weights
```

**Entonces** el sistema debe:

1. Entrenar un modelo Random Forest utilizando los criterios normalizados.  
2. Calcular la importancia de cada criterio.  
3. Generar los pesos que serán utilizados posteriormente en el modelo MCDA.

---

## Evidencia de ejecución

Durante la ejecución del pipeline se observó en la consola el paso correspondiente al entrenamiento del modelo:

```text
STEP 4 – Training Random Forest to derive criterion weights
```

El modelo generó métricas de desempeño durante la validación cruzada:

```text
Cross-val F1 scores: mean=0.977 ± 0.004
```

Posteriormente el sistema calculó los pesos de importancia para cada criterio:

```text
protected_area_norm 0.7742
dist_to_grid_norm   0.0863
land_use_norm       0.0425
wind_speed_norm     0.0328
slope_norm          0.0325
dist_to_roads_norm  0.0188
conflict_risk_norm  0.0129
```

---

## Resultado de la prueba

La prueba fue **exitosa**, ya que el sistema entrenó correctamente el modelo Random Forest y generó los pesos de importancia para los criterios utilizados en el modelo MCDA.

Estos pesos son utilizados posteriormente para calcular el puntaje de idoneidad de cada ubicación.

---

## Conexión HU – CP – Resultado

| Historia de Usuario | Caso de Prueba | Resultado |
|---------------------|---------------|-----------|
| HU-14 – Calcular pesos normalizados | CP-02 – Generación de pesos con Random Forest | Aprobado |