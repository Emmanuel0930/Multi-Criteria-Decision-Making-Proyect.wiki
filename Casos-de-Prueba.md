# Caso de Prueba CP-03
**Historia de Usuario asociada:** HU-07 – Seleccionar Área Geográfica

## Descripción
Verificar que el usuario pueda interactuar con el mapa del sistema, visualizar la grilla H3 y seleccionar una región de análisis para consultar información espacial asociada a una ubicación.

---

## Criterios de aceptación

**Dado** que el sistema carga correctamente el mapa interactivo.

**Cuando** el usuario navega sobre el mapa y selecciona una celda o región.

**Entonces** el sistema debe:

1. Mostrar la grilla hexagonal H3 sobre el mapa.
2. Permitir interacción con las celdas.
3. Mostrar información asociada a la ubicación seleccionada.
4. Mantener visible la región seleccionada durante la sesión.

---

## Evidencia de ejecución

### Visualización de la grilla H3 en el mapa

<img width="1919" height="915" alt="image" src="https://github.com/user-attachments/assets/3d820736-d692-4e0c-bb08-c68360c8204c" />

En la interfaz se observa:

- La carga correcta del mapa interactivo.
- La visualización de la grilla hexagonal H3.
- Información multicriterio asociada a la celda seleccionada.
- Métricas espaciales como viento, pendiente, distancia a red y riesgo.

---

## Observaciones, bugs e incidencias identificadas

Durante las pruebas no se presentaron errores críticos que impidieran la visualización del mapa interactivo ni la interacción con las celdas H3. Sin embargo, se identificaron algunos aspectos que pueden mejorarse en futuras iteraciones:

- La persistencia permanente de las coordenadas seleccionadas aún no se encuentra completamente implementada.
- La selección geográfica actualmente se mantiene principalmente durante la sesión activa de la aplicación.
- En resoluciones H3 altas, el mapa puede presentar ligeros retrasos al renderizar una gran cantidad de hexágonos simultáneamente.
- Algunas funcionalidades relacionadas con almacenamiento en backend y recuperación automática de selecciones todavía se encuentran en desarrollo.
- La interacción con el mapa depende del rendimiento del navegador cuando se manejan grandes volúmenes de datos espaciales.

---

## Resultado de la prueba

La prueba fue **satisfactoria**, ya que el sistema permitió visualizar correctamente la grilla H3 e interactuar con las celdas del mapa sin errores críticos. Además, se validó la integración entre la visualización geoespacial y la información multicriterio asociada a cada hexágono.

No obstante, se identificaron oportunidades de mejora relacionadas con persistencia de coordenadas, optimización de renderizado y manejo de grandes volúmenes de datos espaciales.

## Conexión HU – CP – Resultado

# Caso de Prueba CP-04
**Historia de Usuario asociada:** HU-08 – Visualizar Discretización H3

## Descripción
Verificar que el sistema genere correctamente la discretización espacial utilizando celdas H3 y que estas se visualicen sobre el mapa respetando el área geográfica utilizada para el análisis.

---

## Criterios de aceptación

**Dado** que el sistema cuenta con el límite geográfico de Colombia cargado.

**Cuando** se ejecuta la generación de la grilla H3 y se visualiza el mapa interactivo.

**Entonces** el sistema debe:

1. Generar correctamente las celdas hexagonales H3.
2. Mostrar las celdas sobre el mapa.
3. Mantener la discretización dentro del área geográfica cargada.
4. Permitir visualizar información asociada a cada celda.

---

## Evidencia de ejecución

### Generación de la grilla H3

Durante la ejecución del pipeline se observa la creación de la discretización espacial:

```text
STEP 1 – Generating H3 hexagonal grid

[H3-Grid] Polyfill completo: 30,878 hexagonos H3 unicos.
[H3-Grid] Grid H3 generado: 30,878 hexagonos
```

Esto confirma que el sistema generó correctamente las celdas H3 para el área de análisis.

---

### Visualización de celdas H3 sobre el mapa

<img width="1919" height="911" alt="Captura de pantalla 2026-05-18 192033" src="https://github.com/user-attachments/assets/8074d7fc-71b7-478b-9175-28b082cb7eae" />


En la interfaz se observa:

- La visualización de la grilla hexagonal H3.
- La representación espacial de las celdas sobre el mapa.
- La interacción con una celda específica.
- Información geográfica y multicriterio asociada a la celda seleccionada.
- La discretización contenida dentro del área geográfica analizada.

---

## Observaciones, bugs e incidencias identificadas

Durante las pruebas no se presentaron errores críticos relacionados con la generación y visualización de la grilla H3. Sin embargo, se identificaron algunos aspectos que pueden mejorarse en futuras iteraciones:

- El tiempo de renderizado del mapa aumenta cuando se utilizan resoluciones H3 altas debido a la gran cantidad de hexágonos generados.
- La visualización simultánea de miles de celdas puede afectar el rendimiento en navegadores con menor capacidad gráfica.
- Actualmente la resolución H3 debe configurarse manualmente antes de ejecutar el pipeline.
- Algunas optimizaciones de carga progresiva del mapa aún no se encuentran implementadas.
- El sistema todavía puede mejorar el manejo de niveles de detalle dinámicos para reducir carga visual en escalas muy grandes.

---

## Resultado de la prueba

La prueba fue **satisfactoria**, ya que el sistema logró generar correctamente la discretización espacial H3 y visualizar las celdas sobre el mapa interactivo respetando el área geográfica de análisis.

Además, se verificó que cada hexágono funciona como unidad espacial de análisis para el modelo multicriterio. No obstante, se identificaron oportunidades de mejora relacionadas con optimización de renderizado y manejo de grandes volúmenes de datos geoespaciales.


# Caso de Prueba CP-05
**Historia de Usuario asociada:** HU-09 – Seleccionar Criterios Predefinidos

## Descripción
Verificar que el sistema muestre correctamente los criterios técnicos y ambientales predefinidos para configurar el análisis multicriterio y que dichos criterios puedan utilizarse dentro del proyecto.

---

## Criterios de aceptación

**Dado** que el sistema cuenta con criterios precargados para el análisis multicriterio.

**Cuando** el usuario accede a la interfaz principal del sistema.

**Entonces** el sistema debe:

1. Mostrar los criterios predefinidos organizados por categorías.
2. Mostrar los pesos asociados a cada criterio.
3. Permitir utilizar esos criterios dentro del análisis multicriterio.
4. Mantener visibles los criterios durante la ejecución del análisis.

---

## Evidencia de ejecución

### Visualización de criterios predefinidos

<img width="1919" height="765" alt="image" src="https://github.com/user-attachments/assets/86ffae6c-c1c7-44fd-8187-c54e6d7a6e22" />

En la interfaz se observan los criterios precargados utilizados por el sistema para el análisis multicriterio, organizados en categorías como:

- Meteorológicos
- Técnicos y suelo
- Socio-ambientales

También se muestran los pesos asignados a cada criterio, por ejemplo:

- Velocidad del viento
- Densidad del aire
- Índice de turbulencia
- Cercanía a red eléctrica
- Pendiente máxima
- Riesgo de conflicto
- Uso del suelo

---

## Verificación técnica

Los criterios utilizados en el sistema se encuentran definidos previamente dentro de la configuración y son cargados automáticamente durante la ejecución del análisis multicriterio.

Actualmente, los criterios son de tipo fijo/predefinido y se utilizan directamente en el cálculo de puntuaciones del modelo MCDA.

---

## Observaciones, bugs e incidencias identificadas

Durante las pruebas no se presentaron errores críticos relacionados con la carga y utilización de criterios multicriterio. Sin embargo, se identificaron algunos aspectos que pueden mejorarse en futuras iteraciones:

- Los criterios actualmente se encuentran definidos directamente en el código fuente y no pueden ser gestionados dinámicamente desde la interfaz.
- No existe todavía una persistencia completa de criterios asociada a proyectos específicos.
- El endpoint dedicado para consulta dinámica de criterios (`GET /criteria`) aún no se encuentra implementado.
- Algunos pesos y configuraciones continúan dependiendo de valores precargados manualmente.
- La modificación de criterios requiere actualmente cambios en archivos de configuración del sistema.

---

## Resultado de la prueba

La prueba fue **satisfactoria**, ya que el sistema logró cargar correctamente los criterios técnicos y ambientales utilizados en el análisis multicriterio y mostrarlos dentro de la interfaz.

Además, se verificó que dichos criterios participan correctamente en el cálculo de puntuaciones del modelo. No obstante, se identificaron oportunidades de mejora relacionadas con persistencia, administración dinámica de criterios y desacoplamiento de configuraciones definidas en código.
Algunas funcionalidades relacionadas con persistencia y endpoints aún pueden encontrarse en desarrollo.

---

# Caso de Prueba CP-06
**Historia de Usuario asociada:** HU-11 – Procesamiento por bloques para escala masiva

## Descripción
Se verifico que el sistema pudiera ejecutar el análisis multicriterio procesando grandes cantidades de hexágonos H3 sin presentar errores de memoria, utilizando procesamiento por bloques (*chunking*) para optimizar el consumo de RAM.

---

## Criterios de aceptación

**Dado** que el sistema trabaja con miles de hexágonos H3 para el análisis espacial.

**Cuando** ejecuto el pipeline con una resolución alta:

```bash
python main.py --resolution 7
```

**Entonces** el sistema debe:

1. Procesar correctamente los hexágonos sin agotar la memoria RAM.
2. Ejecutar el cálculo espacial utilizando procesamiento por bloques.
3. Generar correctamente los archivos de salida.
4. Mantener estabilidad durante toda la ejecución.

---

## Evidencia de ejecución

### Implementación de chunking

En el archivo `feature_engineering.py` implementé el procesamiento por bloques mediante un tamaño configurable de chunk:

```python
CHUNK_SIZE: int = 20_000
```

Además, el cálculo espacial se ejecuta por partes utilizando:

```python
for chunk_idx in range(n_chunks):
```

Con esto se evita cargar matrices demasiado grandes en memoria.

---

### Ejecución con resolución alta

<img width="974" height="278" alt="Captura de pantalla 2026-05-18 222833" src="https://github.com/user-attachments/assets/c8f37231-7a29-4908-aad5-04bce7c5d130" />

Durante la prueba se ejecuto el sistema con resolución H3 = 7 y el pipeline logró completarse correctamente generando todos los archivos esperados.

Archivos generados:

- `map_interactive.html`
- `suitability_scores.csv`
- `suitability_scores.geojson`
- `feature_correlation.png`
- `summary_report.txt`

La ejecución finalizó sin errores relacionados con memoria o procesamiento.

---

## Observaciones, bugs e incidencias identificadas

Durante las pruebas no se presentaron errores críticos relacionados con la ejecución del procesamiento por bloques ni fallos de memoria durante el análisis. Sin embargo, se identificaron algunos aspectos que pueden mejorarse en futuras iteraciones:

- El cálculo automático de `chunk_size` basado en la memoria RAM disponible aún no se encuentra implementado.
- El sistema actualmente utiliza un valor fijo de `CHUNK_SIZE`, configurado manualmente en el código.
- No existe todavía un monitoreo explícito del uso de memoria RAM durante la ejecución.
- El progreso detallado por chunk no se imprime en consola mediante una opción `verbose=True`.
- Aún no se implementa una validación automática que compare matemáticamente los resultados obtenidos con y sin chunking.

---

## Resultado de la prueba

La prueba fue **satisfactoria**, ya que el sistema logró procesar correctamente grandes cantidades de hexágonos H3 utilizando procesamiento optimizado por bloques sin presentar errores críticos de memoria.

Además, se verificó que el pipeline puede ejecutarse exitosamente con resoluciones H3 altas y generar los archivos de salida esperados. No obstante, se identificaron oportunidades de mejora relacionadas con automatización de configuración, monitoreo de recursos y validaciones avanzadas del procesamiento por chunking.

---

# Caso de Prueba CP-07
**Historia de Usuario asociada:** HU-12 – Comparación por Pares (AHP)

## Descripción
Se verificó que el sistema permitiera construir correctamente una matriz de comparación por pares utilizando el método AHP (Analytic Hierarchy Process), aplicando la escala de Saaty y garantizando automáticamente la reciprocidad entre criterios.

---

## Criterios de aceptación

**Dado** que el sistema cuenta con criterios previamente definidos para el análisis multicriterio.

**Cuando** se ejecuta el pipeline utilizando el algoritmo AHP:

```bash
python main.py
```

y se selecciona la opción:

```text
2. AHP (Analytic Hierarchy Process)
```

**Entonces** el sistema debe:

1. Generar automáticamente una matriz NxN de comparación.
2. Aplicar correctamente la escala AHP de 1 a 9.
3. Garantizar reciprocidad automática entre comparaciones.
4. Almacenar la matriz utilizada durante el análisis.

---

## Evidencia de ejecución

### Definición de criterios AHP

En `main.py` se definieron los criterios utilizados para la matriz AHP:

```python
AHP_CRITERIA: List[str] = [
    "wind_speed_norm",
    "slope_norm",
    "dist_to_grid_norm",
    "dist_to_roads_norm",
    "land_use_norm",
    "protected_area_norm",
    "conflict_risk_norm",
]
```

Esto permite construir automáticamente una matriz NxN según la cantidad de criterios definidos.

---

### Comparaciones utilizando escala AHP

Las comparaciones entre criterios se configuraron mediante:

```python
AHP_COMPARISONS: Dict[Tuple[str, str], float]
```

Ejemplos utilizados:

```python
("wind_speed_norm", "slope_norm"): 5
("wind_speed_norm", "dist_to_grid_norm"): 3
("land_use_norm", "conflict_risk_norm"): 3
```

Estos valores corresponden a la escala de Saaty utilizada en AHP.

---

### Reciprocidad automática

La reciprocidad entre criterios se genera automáticamente dentro del sistema.

Por ejemplo:

```python
("wind_speed_norm", "slope_norm"): 5
```

implica automáticamente:

```python
("slope_norm", "wind_speed_norm"): 1/5
```

Esto evita inconsistencias manuales en la matriz de comparación.

---

### Ejecución del modelo AHP

<img width="946" height="221" alt="Captura de pantalla 2026-05-18 224251" src="https://github.com/user-attachments/assets/5436e69e-f05d-438f-916d-72da09ec8f19" />
<img width="598" height="136" alt="Captura de pantalla 2026-05-18 224445" src="https://github.com/user-attachments/assets/b04330a9-fc3a-44bb-b7a4-cb7a377fc73d" />
<img width="1240" height="271" alt="Captura de pantalla 2026-05-18 224631" src="https://github.com/user-attachments/assets/50d18d64-4463-473f-9b0f-e8f22d87c174" />


Durante la ejecución del pipeline se observó:

- Construcción automática de la matriz AHP.
- Cálculo de pesos para cada criterio.
- Verificación de consistencia mediante el índice CR.
- Generación del ranking de ubicaciones utilizando los pesos obtenidos.

---

## Observaciones, bugs e incidencias identificadas

Durante las pruebas no se presentaron errores críticos relacionados con la ejecución del modelo AHP ni con la generación de la matriz de comparación por pares. Sin embargo, se identificaron algunos aspectos que pueden mejorarse en futuras iteraciones:

- La matriz AHP actualmente se encuentra definida directamente en el código y no puede modificarse dinámicamente desde la interfaz.
- No existe todavía persistencia permanente de la matriz de comparación en base de datos o backend.
- La modificación de comparaciones entre criterios requiere cambios manuales en `AHP_COMPARISONS`.
- El sistema aún puede mejorar la validación automática de inconsistencias extremas en matrices AHP muy grandes.
- Algunas configuraciones relacionadas con pesos y comparaciones siguen dependiendo de parámetros precargados manualmente.

---

## Resultado de la prueba

La prueba fue **satisfactoria**, ya que el sistema logró construir correctamente la matriz de comparación por pares utilizando el método AHP, aplicando la escala de Saaty y garantizando reciprocidad automática entre criterios.

Además, se verificó el cálculo de pesos y consistencia de la matriz durante la ejecución del pipeline. No obstante, se identificaron oportunidades de mejora relacionadas con persistencia, configuración dinámica y administración de matrices desde interfaz.

# Caso de Prueba CP-08
**Historia de Usuario asociada:** HU-13 – Cálculo vectorizado del índice de preferencia PROMETHEE

## Descripción
Se verificó que el sistema realizara el cálculo del índice de preferencia PROMETHEE II utilizando operaciones vectorizadas con NumPy, evitando loops dobles explícitos en Python y permitiendo procesar grandes cantidades de hexágonos H3 de forma eficiente.

---

## Criterios de aceptación

**Dado** que el sistema ejecuta el análisis multicriterio sobre miles de alternativas H3.

**Cuando** se ejecuta el cálculo PROMETHEE II:

```bash
python bwm_promethee.py
```

**Entonces** el sistema debe:

1. Calcular las diferencias entre alternativas utilizando broadcasting de NumPy.
2. Acumular correctamente el índice de preferencia global ponderado.
3. Reemplazar automáticamente valores `NaN` por `0.0`.
4. Ejecutar el procesamiento sin utilizar loops dobles explícitos sobre todas las alternativas.

---

## Evidencia de ejecución

### Cálculo vectorizado mediante broadcasting NumPy

En `bwm_promethee.py` se implementó el cálculo de diferencias utilizando broadcasting:

```python
D = col_chunk[:, None] - col_all[None, :]
```

Esto permite calcular simultáneamente las diferencias entre alternativas sin utilizar loops dobles explícitos en Python.

---

### Acumulación del índice de preferencia global

El índice PROMETHEE global se calcula acumulando la contribución ponderada de cada criterio:

```python
phi_plus[start:end] += w[ci] * P.sum(axis=1)
phi_minus           += w[ci] * P.sum(axis=0)
```

Con esto el sistema calcula los flujos positivos y negativos utilizados por PROMETHEE II.

---

### Manejo de valores NaN

Antes del cálculo, los valores faltantes se reemplazan automáticamente por `0.0`:

```python
M = norm_df[criteria].fillna(0.0).to_numpy(dtype=float)
```

Esto evita errores numéricos durante el procesamiento vectorizado.

---

### Ejecución del modelo PROMETHEE II

<img width="1319" height="348" alt="image" src="https://github.com/user-attachments/assets/7daf276f-2665-490b-b14b-a7970f05761f" />


Durante la ejecución se observó:

- Procesamiento vectorizado utilizando NumPy.
- Cálculo de flujos PROMETHEE II.
- Procesamiento por bloques (*chunking*).
- Generación de puntuaciones multicriterio para miles de hexágonos.

---

## Observaciones, bugs e incidencias identificadas

Durante las pruebas no se presentaron errores críticos relacionados con el cálculo vectorizado ni con la ejecución del modelo PROMETHEE II. Sin embargo, se identificaron algunos aspectos importantes durante el procesamiento masivo de hexágonos:

- El sistema generó correctamente resultados para 216,196 hexágonos H3 utilizando procesamiento vectorizado y chunking.
- Durante la generación del mapa interactivo se detectó un tamaño elevado del archivo HTML (~35 MB), lo cual puede afectar el rendimiento de visualización en algunos navegadores.
- El sistema mostró automáticamente una advertencia recomendando limitar la resolución máxima del mapa para evitar sobrecarga visual y de memoria.
- El procesamiento masivo incrementa significativamente el tiempo de ejecución y tamaño de archivos exportados.
- Aunque el cálculo vectorizado funciona correctamente, aún no existe una validación automática formal comparando resultados vectorizados contra una implementación completamente no vectorizada.

---

## Resultado de la prueba

La prueba fue **satisfactoria**, ya que el sistema logró ejecutar correctamente el modelo BWM + PROMETHEE II sobre más de 200,000 hexágonos H3 utilizando operaciones vectorizadas y procesamiento optimizado por bloques.

Además, se verificó el cálculo de índices de preferencia, manejo de grandes volúmenes de datos y generación de resultados multicriterio a escala masiva. No obstante, se identificaron oportunidades de mejora relacionadas con optimización de visualización, tamaño de archivos generados y validaciones comparativas del modelo vectorizado.

# Caso de Prueba CP-09
**Historia de Usuario asociada:** HU-15 – Mostrar Razón de Consistencia

## Descripción
Se verificó que el sistema calculara correctamente la Razón de Consistencia (CR) y el Índice de Consistencia (CI) del modelo AHP, permitiendo validar la coherencia de las comparaciones realizadas entre criterios.

---

## Criterios de aceptación

**Dado** que el sistema utiliza una matriz de comparación AHP.

**Cuando** se ejecuta el pipeline utilizando el algoritmo AHP.

**Entonces** el sistema debe:

1. Calcular correctamente el Índice de Consistencia (CI).
2. Calcular correctamente la Razón de Consistencia (CR).
3. Mostrar visualmente si la matriz es consistente.
4. Permitir identificar posibles inconsistencias en las comparaciones.

---

## Evidencia de ejecución

### Ejecución del modelo AHP

Durante la ejecución del pipeline se observó:

- Construcción automática de la matriz de comparación.
- Cálculo de pesos AHP.
- Verificación de consistencia.
- Generación del indicador de consistencia para validar la matriz.

---

### Cálculo de consistencia

El sistema calcula automáticamente:

- Valor propio máximo (`λ max`)
- Índice de Consistencia (`CI`)
- Razón de Consistencia (`CR`)

Además, el sistema evalúa si la matriz cumple el umbral de consistencia recomendado en AHP.

---

### Indicador visual de consistencia

Durante la ejecución se muestra un indicador que permite identificar si la matriz es consistente o no.

Por ejemplo:

```text
CR < 0.10  → matriz consistente
CR >= 0.10 → matriz inconsistente
```

Esto permite validar rápidamente la calidad de las comparaciones realizadas entre criterios.

---

## Observaciones, bugs e incidencias identificadas

Durante las pruebas se verificó que el sistema calcula correctamente el Índice de Consistencia (CI) y la Razón de Consistencia (CR) del modelo AHP. Sin embargo, se identificaron varias funcionalidades que aún se encuentran parcialmente implementadas:

- El indicador visual de consistencia todavía no se encuentra implementado completamente en la interfaz.
- Actualmente el resultado de consistencia se visualiza principalmente en consola.
- El usuario aún no cuenta con una representación gráfica clara que permita identificar fácilmente si la matriz es consistente o inconsistente.
- Las comparaciones AHP continúan dependiendo de configuraciones definidas manualmente en código.
- Algunas tareas asociadas a visualización y experiencia de usuario todavía permanecen pendientes dentro de la HU.

---

## Resultado de la prueba

La prueba fue **parcialmente satisfactoria**, ya que el sistema logró calcular correctamente el Índice de Consistencia (CI) y la Razón de Consistencia (CR) del modelo AHP.

No obstante, todavía existen funcionalidades pendientes relacionadas con visualización gráfica, indicadores visuales de consistencia y representación de resultados dentro de la interfaz de usuario.

# Caso de Prueba CP-10
**Historia de Usuario asociada:** HU-16 – Ejecutar Análisis Multicriterio

## Descripción
Se verificó que el sistema ejecutara correctamente el análisis multicriterio AHP sobre las celdas H3 generadas para el territorio colombiano, produciendo resultados de idoneidad para cada alternativa espacial.

---

## Criterios de aceptación

**Dado** que el sistema cuenta con criterios normalizados y pesos AHP definidos.

**Cuando** se ejecuta el pipeline utilizando el algoritmo AHP:

```bash
python main.py
```

y se selecciona:

```text
2. AHP (Analytic Hierarchy Process)
```

**Entonces** el sistema debe:

1. Ejecutar correctamente el análisis multicriterio.
2. Generar resultados de idoneidad para cada celda H3.
3. Integrar correctamente los pesos AHP con las celdas espaciales.
4. Calcular el score final de cada alternativa territorial.

---

## Evidencia de ejecución

### Estado de implementación de la HU

Durante la revisión de la HU se observó que:

- El análisis multicriterio se ejecuta correctamente.
- Se generan resultados para cada celda H3.
- Las tareas principales de integración y scoring se encuentran implementadas.

---

### Ejecución del análisis AHP

<img width="1314" height="742" alt="Captura de pantalla 2026-05-19 010413" src="https://github.com/user-attachments/assets/71c3f220-7c80-49a5-a59a-20c7084f1526" />

Durante la ejecución del pipeline se observó:

- Generación de puntuaciones de idoneidad.
- Cálculo de pesos AHP.
- Ranking de ubicaciones candidatas.
- Exportación de resultados multicriterio.

---

### Resultados generados

El sistema generó archivos de salida como:

- `suitability_scores.csv`
- `suitability_scores.geojson`
- `map_interactive.html`
- `summary_report.txt`

Además, se calcularon puntuaciones individuales para cada hexágono H3 analizado.

---

## Observaciones, bugs e incidencias identificadas

Durante las pruebas no se presentaron errores críticos que impidieran la ejecución del análisis multicriterio. Sin embargo, se identificaron algunos aspectos que pueden mejorarse en futuras iteraciones:

- El tiempo de ejecución puede incrementarse significativamente cuando se utilizan resoluciones H3 muy altas.
- Algunas configuraciones del análisis AHP todavía dependen de parámetros definidos manualmente en el código.
- La visualización de grandes volúmenes de hexágonos puede afectar el rendimiento del mapa interactivo.
- El sistema aún puede mejorar la gestión dinámica de parámetros y configuraciones desde interfaz.

---

## Resultado de la prueba

La prueba fue **satisfactoria**, ya que el sistema logró ejecutar correctamente el análisis multicriterio AHP, calcular puntuaciones territoriales y generar resultados para cada celda H3 analizada.

Además, se verificó la integración entre pesos multicriterio, criterios normalizados y generación de rankings espaciales. No obstante, se identificaron oportunidades de mejora relacionadas con rendimiento, parametrización dinámica y optimización de visualización.

---

# Caso de Prueba CP-11
**Historia de Usuario asociada:** HU-17 – Configuración de comparaciones BWM

## Descripción
Se verificó que el sistema permitiera configurar correctamente las comparaciones del método BWM (Best Worst Method), utilizando valores en escala de 1 a 9 para definir preferencias entre criterios sin necesidad de construir una matriz completa de comparaciones por pares.

---

## Criterios de aceptación

**Dado** que el sistema utiliza el método BWM para calcular pesos multicriterio.

**Cuando** se ingresan las comparaciones del mejor y peor criterio mediante diccionarios de entrada.

**Entonces** el sistema debe:

1. Aceptar valores entre 1 y 9.
2. Identificar automáticamente el mejor y peor criterio.
3. Validar que los criterios ingresados existan en el sistema.
4. Permitir configurar las preferencias sin construir una matriz completa NxN.

---

## Evidencia de ejecución

### Estado de implementación de la HU

Durante la revisión de la HU se observó que:

- El sistema acepta diccionarios `best_to_others` y `others_to_worst`.
- El sistema identifica automáticamente el mejor y peor criterio.
- Algunas tareas relacionadas con validación y documentación todavía permanecen pendientes.

---

### Configuración de comparaciones BWM

En el sistema se utilizan estructuras similares a:

```python
best_to_others = {
    "wind_speed": 1,
    "slope": 5,
    "dist_to_grid": 3
}
```

y:

```python
others_to_worst = {
    "wind_speed": 7,
    "slope": 3,
    "dist_to_grid": 1
}
```

Esto permite configurar preferencias BWM sin necesidad de construir matrices completas de comparación.

---

### Ejecución del modelo BWM

<img width="738" height="239" alt="Captura de pantalla 2026-05-19 013559" src="https://github.com/user-attachments/assets/fb1f3d27-a33b-42f4-8816-a802723b68a1" />

Durante la ejecución del pipeline se observó:

- Identificación automática de criterios.
- Cálculo de pesos BWM.
- Integración de pesos con el análisis multicriterio.
- Generación de resultados territoriales sobre hexágonos H3.

---

## Observaciones, bugs e incidencias identificadas

Durante las pruebas no se presentaron errores críticos que impidieran la ejecución del modelo BWM. Sin embargo, se identificaron algunos aspectos que pueden mejorarse en futuras iteraciones:

- Algunas configuraciones BWM permanecen definidas manualmente en código.
- La documentación esperada para el formato de entrada aún se encuentra incompleta.
- El sistema todavía puede mejorar los mensajes descriptivos de error cuando se ingresan criterios inválidos.
- Actualmente no existe una interfaz gráfica dedicada para edición dinámica de comparaciones BWM.

---

## Resultado de la prueba

La prueba fue **parcialmente satisfactoria**, ya que el sistema logró aceptar configuraciones BWM utilizando comparaciones entre criterios y calcular pesos multicriterio correctamente.

No obstante, todavía existen funcionalidades pendientes relacionadas con validación avanzada de entradas, documentación del formato esperado y manejo descriptivo de errores.

---

# Caso de Prueba CP-12
**Historia de Usuario asociada:** HU-18 – Calcular Puntaje por Celda

## Descripción
Se verificó que el sistema calculara correctamente un puntaje de idoneidad para cada celda H3 del territorio analizado, utilizando los criterios multicriterio y los pesos definidos por el modelo seleccionado.

---

## Criterios de aceptación

**Dado** que el sistema cuenta con criterios espaciales normalizados y pesos multicriterio definidos.

**Cuando** se ejecuta el análisis multicriterio sobre las celdas H3.

**Entonces** el sistema debe:

1. Generar un puntaje numérico para cada celda.
2. Calcular el score utilizando los pesos definidos por el modelo.
3. Asociar correctamente los criterios espaciales a cada hexágono.
4. Exportar los resultados generados.

---

## Evidencia de ejecución

### Estado de implementación de la HU


Durante la revisión de la HU se observó que:

- El sistema genera un puntaje numérico para las celdas H3.
- Algunas funcionalidades relacionadas con almacenamiento y persistencia todavía permanecen pendientes.
- Varias tareas de integración aún no se encuentran completamente finalizadas.

---

### Cálculo de puntuaciones multicriterio

Durante la ejecución del pipeline se observaron resultados como:

```text
TOP WIND FARM CANDIDATE LOCATIONS
```

y generación de archivos:

```text
suitability_scores.csv
suitability_scores.geojson
```

Esto evidencia que el sistema calcula y almacena puntuaciones territoriales para cada hexágono analizado.

---

### Visualización de scores por celda

<img width="1901" height="905" alt="Captura de pantalla 2026-05-19 155607" src="https://github.com/user-attachments/assets/cc3cf7b1-92dd-4bb9-accd-e7eac7eb34d9" />


En el mapa interactivo se visualizaron:

- Hexágonos H3.
- Puntajes de idoneidad.
- Variables asociadas a cada celda.
- Ranking territorial multicriterio.

---

## Observaciones, bugs e incidencias identificadas

Durante las pruebas no se presentaron errores críticos relacionados con el cálculo de puntuaciones por celda. Sin embargo, se identificaron algunos aspectos que pueden mejorarse en futuras iteraciones:

- La persistencia permanente de resultados en base de datos todavía no se encuentra completamente implementada.
- Algunas tareas relacionadas con asociación dinámica de criterios continúan pendientes.
- El cálculo de scores depende actualmente de configuraciones definidas manualmente en el pipeline.
- El rendimiento puede verse afectado cuando se utilizan resoluciones H3 extremadamente altas debido al volumen de hexágonos procesados.
- La visualización simultánea de grandes cantidades de celdas puede incrementar el tiempo de carga del mapa interactivo.

---

## Resultado de la prueba

La prueba fue **parcialmente satisfactoria**, ya que el sistema logró calcular correctamente puntuaciones de idoneidad para las celdas H3 analizadas y generar resultados territoriales multicriterio.

No obstante, todavía existen funcionalidades pendientes relacionadas con persistencia completa de resultados, integración dinámica de criterios y optimización de rendimiento para escenarios masivos.

---

# Caso de Prueba CP-13
**Historia de Usuario asociada:** HU-19 – Clasificar Zonas

## Descripción
Se verificó que el sistema clasificara las celdas H3 en diferentes niveles de idoneidad territorial a partir de los puntajes generados por el análisis multicriterio, facilitando la interpretación visual de los resultados.

---

## Criterios de aceptación

**Dado** que el sistema ya calculó los puntajes de idoneidad para las celdas H3.

**Cuando** se ejecuta el pipeline multicriterio.

**Entonces** el sistema debe:

1. Clasificar cada celda según su nivel de idoneidad.
2. Asociar las clasificaciones a rangos definidos de puntuación.
3. Guardar la clasificación junto a los resultados generados.
4. Permitir interpretar visualmente las zonas más y menos aptas.

---

## Evidencia de ejecución

### Visualización de zonas clasificadas

<img width="1919" height="911" alt="Captura de pantalla 2026-05-19 193142" src="https://github.com/user-attachments/assets/8bd6cee2-7380-4846-95cb-10557466db82" />


Durante la ejecución del sistema se observaron:

- Hexágonos H3 coloreados según su nivel de idoneidad.
- Diferencias visuales entre zonas más y menos aptas.
- Escala territorial de puntuaciones multicriterio.

---

### Generación de ranking territorial

En consola se generaron resultados como:

```text
TOP WIND FARM CANDIDATE LOCATIONS
```

incluyendo:

```text
suitability_score
```

Esto permitió clasificar territorialmente las zonas según su puntuación multicriterio.

---

### Archivos exportados

El sistema generó archivos como:

```text
suitability_scores.csv
suitability_scores.geojson
map_interactive.html
```

Los resultados contienen tanto la puntuación como la información espacial asociada a cada hexágono.

---

## Observaciones, bugs e incidencias identificadas

Durante las pruebas no se presentaron errores críticos relacionados con la clasificación territorial de las zonas. Sin embargo, se identificaron algunos aspectos que pueden mejorarse en futuras iteraciones:

- Las categorías de clasificación actualmente dependen de rangos definidos manualmente en el sistema.
- No existe todavía una interfaz dinámica para modificar rangos de clasificación desde la UI.
- La persistencia completa de categorías en base de datos aún no se encuentra implementada.
- En resoluciones H3 muy altas, la visualización de grandes cantidades de celdas puede afectar el rendimiento del mapa interactivo.
- Algunas clasificaciones pueden variar significativamente dependiendo del algoritmo multicriterio seleccionado (AHP, WLC o BWM + PROMETHEE II).

---

## Resultado de la prueba

La prueba fue **parcialmente satisfactoria**, ya que el sistema logró clasificar correctamente las celdas H3 según su nivel de idoneidad territorial y generar resultados interpretables visualmente.

No obstante, todavía existen oportunidades de mejora relacionadas con parametrización dinámica de rangos, persistencia avanzada y optimización de visualización para escenarios masivos.

---

# Caso de Prueba CP-14
**Historia de Usuario asociada:** HU-20 – Visualizar Resultados en Mapa

## Descripción
Se verificó que el sistema permitiera visualizar los resultados multicriterio sobre un mapa interactivo, utilizando hexágonos H3 coloreados según el nivel de idoneidad territorial para facilitar el análisis espacial de las zonas evaluadas.

---

## Criterios de aceptación

**Dado** que el sistema ya calculó los puntajes multicriterio para las celdas H3.

**Cuando** se visualizan los resultados en el mapa interactivo.

**Entonces** el sistema debe:

1. Pintar las celdas según su clasificación o nivel de idoneidad.
2. Mostrar una leyenda de colores para interpretar los resultados.
3. Permitir consultar información asociada a una celda seleccionada.
4. Facilitar el análisis espacial de las zonas evaluadas.

---

## Evidencia de ejecución

### Estado de implementación de la HU

Durante la revisión de la HU se observó que:

- Las celdas se renderizan correctamente utilizando colores.
- El sistema muestra una leyenda visual de puntuaciones.
- Algunas funcionalidades relacionadas con interacción avanzada todavía permanecen pendientes.

---

### Visualización de resultados sobre mapa H3

<img width="1602" height="874" alt="image" src="https://github.com/user-attachments/assets/9bbc013a-accd-436e-8978-18e326d8c085" />

Durante la ejecución del sistema se observó:

- Hexágonos H3 coloreados según nivel de idoneidad.
- Escala visual de puntuación territorial.
- Panel lateral con información multicriterio.
- Visualización espacial interactiva de resultados.

---

### Leyenda visual de clasificación

El sistema muestra una leyenda visual de colores para interpretar las puntuaciones de idoneidad:

```text
PUNTUACIÓN DE IDONEIDAD
0 ------------------ 10
```

Esto facilita identificar visualmente zonas más y menos aptas dentro del territorio analizado.

---

## Observaciones, bugs e incidencias identificadas

Durante las pruebas no se presentaron errores críticos relacionados con la visualización geoespacial de resultados ni con la interacción sobre las celdas H3. Sin embargo, se identificaron algunos aspectos que pueden mejorarse en futuras iteraciones:

- El rendimiento del mapa puede disminuir cuando se renderizan cientos de miles de hexágonos simultáneamente.
- Algunas funcionalidades avanzadas de filtrado y exploración espacial aún permanecen pendientes.
- La visualización depende significativamente del rendimiento gráfico y memoria disponible en el navegador.
- El tamaño del mapa interactivo puede crecer considerablemente en resoluciones H3 altas.
- La carga inicial del mapa puede tardar más tiempo cuando se generan archivos HTML de gran tamaño.

---

## Resultado de la prueba

La prueba fue **satisfactoria**, ya que el sistema logró visualizar correctamente los resultados multicriterio sobre el mapa interactivo utilizando hexágonos H3 coloreados, leyendas visuales y paneles de información por celda.

Además, se verificó que al seleccionar una celda el sistema muestra correctamente su puntaje de idoneidad y variables asociadas, facilitando el análisis espacial del territorio evaluado.

# Caso de Prueba CP-15
**Historia de Usuario asociada:** HU-21 – Ver explicación por celda (XAI)

## Descripción
Se verificó que el sistema permitiera consultar la explicación de una celda H3 específica, mostrando la contribución de los criterios multicriterio utilizados para calcular la puntuación de idoneidad territorial.

---

## Criterios de aceptación

**Dado** que el sistema ya calculó las puntuaciones multicriterio para las celdas H3.

**Cuando** el usuario selecciona una celda en el mapa interactivo.

**Entonces** el sistema debe:

1. Mostrar la puntuación total de la celda.
2. Mostrar los criterios asociados a la evaluación territorial.
3. Permitir interpretar cómo se obtuvo el resultado multicriterio.
4. Relacionar los valores mostrados con los pesos definidos por el modelo AHP.

---

## Evidencia de ejecución

### Visualización de explicación por celda

<img width="327" height="821" alt="image" src="https://github.com/user-attachments/assets/a5c6ba18-d4d2-445a-bdb2-1cf71aba6fd9" />

Durante la interacción con el mapa se observó:

- Visualización del puntaje total de la celda.
- Variables territoriales asociadas al hexágono seleccionado.
- Información multicriterio utilizada durante el análisis.
- Relación entre criterios espaciales y puntuación obtenida.

---

### Información mostrada por celda

Al seleccionar un hexágono H3, el sistema muestra información como:

```text
PUNTUACIÓN
3.2

VIENTO
5.2 m/s

PENDIENTE
16.1 deg

DIST. RED
33 km
```

Esto permite interpretar parcialmente cómo se obtuvo el resultado territorial para la celda seleccionada.

---

### Relación con pesos multicriterio

El sistema utiliza los pesos definidos mediante AHP para calcular la puntuación final de cada celda.

Durante la ejecución del pipeline se verificó:

```text
REPORTE AHP
```

y generación de pesos multicriterio asociados a los criterios espaciales utilizados en el cálculo.

---

## Observaciones, bugs e incidencias identificadas

Durante las pruebas no se presentaron errores críticos relacionados con la visualización de información por celda. Sin embargo, se identificaron algunos aspectos que pueden mejorarse en futuras iteraciones:

- La explicación XAI actualmente muestra principalmente variables y resultados finales, pero no desglosa explícitamente la contribución matemática individual de cada criterio sobre el score final.
- Algunas relaciones entre pesos AHP y puntuación territorial todavía requieren interpretación manual por parte del usuario.
- El sistema aún puede mejorar la visualización gráfica de contribuciones individuales mediante diagramas o barras explicativas.
- No existe todavía una interfaz avanzada dedicada exclusivamente a interpretabilidad y explicabilidad del modelo multicriterio.
- La explicación depende de la información cargada en el panel lateral del mapa interactivo.

---

## Resultado de la prueba

La prueba fue **parcialmente satisfactoria**, ya que el sistema logró mostrar correctamente la puntuación total y variables asociadas a cada celda H3 seleccionada dentro del mapa interactivo.

No obstante, todavía existen oportunidades de mejora relacionadas con explicabilidad avanzada, desglose explícito de contribuciones individuales y visualización detallada de pesos multicriterio sobre el resultado final.

---

# Caso de Prueba CP-16
**Historia de Usuario asociada:** HU-22 – Guardar ejecución del análisis

## Descripción
Se verificó que el sistema almacenara las ejecuciones del análisis multicriterio junto con información asociada como fecha, configuración y parámetros utilizados, permitiendo reutilizar resultados previamente calculados cuando el input no cambia.

---

## Criterios de aceptación

**Dado** que el sistema ejecuta análisis multicriterio sobre hexágonos H3.

**Cuando** se ejecuta nuevamente el análisis utilizando los mismos parámetros.

**Entonces** el sistema debe:

1. Guardar información de la ejecución realizada.
2. Almacenar parámetros y configuraciones utilizadas.
3. Registrar fecha y hora de ejecución.
4. Permitir reutilizar resultados previamente generados sin recalcular completamente el modelo.

---

## Evidencia de ejecución

### Uso de sistema de caché

Durante la ejecución del pipeline se observó:

```text
[Cache] 'bwm_promethee': caché válida cargada
```

y:

```text
guardado 2026-05-18T22:31:57Z
```

Esto demuestra que el sistema reutiliza resultados previamente calculados cuando los parámetros de entrada no cambian.

---

### Reutilización de resultados

En ejecuciones posteriores el sistema evitó recalcular completamente el modelo y reutilizó archivos almacenados previamente:

```text
bwm_promethee.json
```

Esto permitió reducir tiempos de ejecución y evitar procesamiento redundante.

---

### Parámetros y configuración utilizados

Durante la ejecución del pipeline se almacenaron configuraciones asociadas al análisis, incluyendo:

- Algoritmo seleccionado.
- Resolución H3.
- Pesos multicriterio.
- Configuración del modelo.
- Resultados territoriales generados.

---

## Observaciones, bugs e incidencias identificadas

Durante las pruebas no se presentaron errores críticos relacionados con el almacenamiento y reutilización de ejecuciones. Sin embargo, se identificaron algunos aspectos que pueden mejorarse en futuras iteraciones:

- El sistema actualmente utiliza principalmente archivos de caché y no una base de datos persistente para historial completo de ejecuciones.
- Algunas configuraciones todavía dependen de archivos JSON generados manualmente durante el pipeline.
- No existe todavía una interfaz visual dedicada para consultar ejecuciones históricas.
- El control de cambios entre parámetros puede mejorar para detectar diferencias más complejas entre ejecuciones.
- El almacenamiento de archivos grandes puede incrementar el uso de espacio en disco cuando se manejan resoluciones H3 altas.

---

## Resultado de la prueba

La prueba fue **satisfactoria**, ya que el sistema logró almacenar ejecuciones previas del análisis multicriterio y reutilizar resultados cuando los parámetros utilizados permanecían sin cambios.

Además, se verificó el uso de archivos de caché y registro temporal de ejecuciones para evitar recalcular innecesariamente el modelo. No obstante, se identificaron oportunidades de mejora relacionadas con persistencia avanzada, historial de ejecuciones y administración dinámica de resultados almacenados.

---

# Caso de Prueba CP-17
**Historia de Usuario asociada:** HU-23 – Cálculo del flujo neto y ranking final

## Descripción
Se verificó que el sistema calculara correctamente los flujos PROMETHEE II (φ⁺, φ⁻ y φ neto) para cada hexágono H3 analizado, permitiendo generar un ranking territorial de las zonas más aptas para instalación de parques eólicos.

---

## Criterios de aceptación

**Dado** que el sistema ejecuta el modelo multicriterio BWM + PROMETHEE II.

**Cuando** se procesa el análisis sobre las alternativas territoriales.

**Entonces** el sistema debe:

1. Calcular el flujo positivo (φ⁺) para cada alternativa.
2. Calcular el flujo negativo (φ⁻) para cada alternativa.
3. Calcular el flujo neto φ = φ⁺ − φ⁻.
4. Guardar el score final en la columna definida por `score_column`.
5. Retornar el DataFrame con las columnas originales y la puntuación multicriterio final.

---

## Evidencia de ejecución

### Ejecución del modelo BWM + PROMETHEE II

<img width="738" height="239" alt="Captura de pantalla 2026-05-19 013559" src="https://github.com/user-attachments/assets/be264d69-d9df-4a9f-90e8-95b62e6f98d0" />


Durante la ejecución del pipeline se observó:

```text
✓ Seleccionado: BWM + PROMETHEE II
```

y:

```text
Algoritmo seleccionado: BWM
```

Esto evidencia que el sistema ejecuta el modelo multicriterio PROMETHEE II sobre los hexágonos H3.

---

### Cálculo de flujos PROMETHEE II

En el código del sistema se implementa el cálculo de los flujos positivos y negativos mediante operaciones vectorizadas:

```python
phi_plus[start:end] += w[ci] * P.sum(axis=1)
phi_minus           += w[ci] * P.sum(axis=0)
```

Posteriormente se calcula el flujo neto:

```python
phi = phi_plus - phi_minus
```

Esto permite generar el ranking final de alternativas territoriales.

---

### Generación de ranking territorial

Durante la ejecución se generaron resultados como:

```text
TOP WIND FARM CANDIDATE LOCATIONS
```

y archivos:

```text
suitability_scores.csv
suitability_scores.geojson
```

Los resultados contienen información territorial y puntuaciones multicriterio asociadas a cada celda H3.

---

## Observaciones, bugs e incidencias identificadas

Durante las pruebas no se presentaron errores críticos relacionados con el cálculo de flujos PROMETHEE II ni con la generación del ranking final. Sin embargo, se identificaron algunos aspectos que pueden mejorarse en futuras iteraciones:

- El procesamiento PROMETHEE II puede incrementar significativamente el tiempo de ejecución cuando se utilizan resoluciones H3 extremadamente altas.
- El cálculo de flujos depende intensivamente de operaciones NumPy en memoria, lo cual puede afectar equipos con recursos limitados.
- Actualmente no existe una visualización explícita de φ⁺ y φ⁻ dentro de la interfaz gráfica.
- Algunas configuraciones avanzadas de PROMETHEE II todavía requieren modificación manual desde código.
- Los archivos generados pueden alcanzar tamaños elevados cuando se procesan cientos de miles de hexágonos simultáneamente.

---

## Resultado de la prueba

La prueba fue **satisfactoria**, ya que el sistema logró calcular correctamente los flujos positivos, negativos y el flujo neto PROMETHEE II para las alternativas territoriales analizadas.

Además, se verificó la generación del ranking multicriterio final y el almacenamiento de resultados asociados a cada celda H3. No obstante, se identificaron oportunidades de mejora relacionadas con visualización avanzada, optimización de memoria y parametrización dinámica del modelo.

---

# Caso de Prueba CP-18
**Historia de Usuario asociada:** HU-24 – Pipeline unificado BWM + PROMETHEE

## Descripción
Se verificó que el sistema ejecutara de manera unificada el proceso multicriterio BWM + PROMETHEE II mediante una única llamada de ejecución, permitiendo reemplazar el pipeline tradicional AHP + WLC sin modificar la interfaz general del sistema.

---

## Criterios de aceptación

**Dado** que el sistema cuenta con un DataFrame normalizado y criterios multicriterio definidos.

**Cuando** se ejecuta el pipeline BWM + PROMETHEE II.

**Entonces** el sistema debe:

1. Aceptar el mismo tipo de entrada utilizado por el pipeline AHP.
2. Ejecutar automáticamente BWM y PROMETHEE II en secuencia.
3. Validar la existencia de criterios antes de iniciar el cálculo.
4. Retornar un DataFrame con exactamente una nueva columna correspondiente al score multicriterio.

---

## Evidencia de ejecución

### Ejecución unificada del pipeline BWM + PROMETHEE II

Durante la ejecución del sistema se observó:

```text
✓ Seleccionado: BWM + PROMETHEE II
```

y posteriormente:

```text
PIPELINE COMPLETO [BWM]
```

Esto evidencia que el sistema ejecuta automáticamente el pipeline multicriterio completo utilizando una sola selección de algoritmo.

---

### Integración secuencial BWM + PROMETHEE II

El sistema ejecuta automáticamente:

1. Cálculo de pesos BWM.
2. Cálculo de preferencias PROMETHEE II.
3. Generación del ranking territorial.
4. Exportación de resultados multicriterio.

Todo el flujo se realiza sin intervención manual adicional del usuario.

---

### Validación de criterios

Durante la ejecución se verificó que el sistema utiliza los criterios normalizados presentes en el DataFrame para construir el análisis multicriterio.

Además, el pipeline depende de columnas previamente definidas dentro del conjunto de datos espacial normalizado.

---

### Resultados generados

El sistema generó archivos como:

```text
bwm_promethee.json
suitability_scores.csv
suitability_scores.geojson
map_interactive.html
```

Esto demuestra que el pipeline retorna resultados territoriales completos asociados a cada hexágono H3.

---

## Observaciones, bugs e incidencias identificadas

Durante las pruebas no se presentaron errores críticos relacionados con la ejecución unificada del pipeline BWM + PROMETHEE II. Sin embargo, se identificaron algunos aspectos que pueden mejorarse en futuras iteraciones:

- La validación explícita mediante `ValueError` para criterios inexistentes todavía puede fortalecerse con mensajes más descriptivos.
- Algunas configuraciones internas del pipeline continúan dependiendo de parámetros definidos manualmente en código.
- El sistema aún puede mejorar la modularidad de configuración entre BWM y PROMETHEE II.
- El procesamiento masivo puede incrementar significativamente el tiempo de ejecución y tamaño de archivos generados.
- Actualmente no existe una interfaz visual dedicada para configurar dinámicamente parámetros avanzados del pipeline BWM + PROMETHEE II.

---

## Resultado de la prueba

La prueba fue **satisfactoria**, ya que el sistema logró ejecutar correctamente el pipeline unificado BWM + PROMETHEE II utilizando una única selección de algoritmo y generando resultados multicriterio territoriales completos.

Además, se verificó la integración automática entre cálculo de pesos, evaluación PROMETHEE II y generación de rankings espaciales. No obstante, se identificaron oportunidades de mejora relacionadas con validación avanzada, parametrización dinámica y modularidad interna del pipeline.

---

# Caso de Prueba CP-19
**Historia de Usuario asociada:** HU-25 – Cálculo de pesos con Best Worst Method

## Descripción
Se verificó que el sistema resolviera automáticamente el modelo de optimización BWM (Best Worst Method) para calcular pesos multicriterio normalizados, evitando cálculos manuales y garantizando consistencia numérica en los resultados.

---

## Criterios de aceptación

**Dado** que el sistema cuenta con criterios definidos y comparaciones BWM configuradas.

**Cuando** se ejecuta el cálculo de pesos mediante BWM.

**Entonces** el sistema debe:

1. Generar pesos normalizados cuya suma sea igual a 1.
2. Resolver automáticamente el modelo de optimización utilizando el solver HiGHS.
3. Normalizar los pesos después de la optimización.
4. Asignar el peso más alto al criterio identificado como “mejor”.
5. Manejar errores del solver mediante excepciones apropiadas.

---

## Evidencia de ejecución

### Ejecución del modelo BWM

Durante la ejecución del pipeline se observó:

```text
✓ Seleccionado: BWM + PROMETHEE II
```

y posteriormente:

```text
Algoritmo seleccionado: BWM
```

Esto evidencia que el sistema ejecuta automáticamente el cálculo de pesos utilizando Best Worst Method.

---

### Cálculo y normalización de pesos

Durante el procesamiento se verificó que:

- Los pesos multicriterio son utilizados posteriormente por PROMETHEE II.
- Los pesos calculados son normalizados antes de generar el ranking territorial.
- El criterio definido como “mejor” recibe mayor importancia relativa dentro del modelo.

---

### Integración con el pipeline multicriterio

El cálculo BWM se integró correctamente con:

- PROMETHEE II.
- Generación de ranking territorial.
- Exportación de resultados.
- Visualización espacial sobre hexágonos H3.

---

### Resultados generados

El sistema generó archivos como:

```text
bwm_promethee.json
suitability_scores.csv
summary_report.txt
```

Esto demuestra que los pesos calculados fueron utilizados correctamente durante el análisis multicriterio.

---

## Observaciones, bugs e incidencias identificadas

Durante las pruebas no se presentaron errores críticos relacionados con el cálculo automático de pesos mediante BWM. Sin embargo, se identificaron algunos aspectos que pueden mejorarse en futuras iteraciones:

- El estado interno retornado por el solver HiGHS todavía no se visualiza explícitamente dentro de la interfaz del sistema.
- La validación automática de tolerancia numérica aún puede fortalecerse mediante pruebas unitarias adicionales.
- Algunas configuraciones del modelo BWM permanecen definidas manualmente en código.
- El sistema todavía puede mejorar los mensajes descriptivos cuando ocurre una falla del solver.
- Actualmente no existe una visualización gráfica detallada de distribución de pesos multicriterio.

---

## Resultado de la prueba

La prueba fue **satisfactoria**, ya que el sistema logró calcular automáticamente pesos multicriterio utilizando Best Worst Method e integrarlos correctamente dentro del pipeline territorial multicriterio.

Además, se verificó la normalización de pesos y la asignación de mayor importancia relativa al criterio identificado como “mejor”. No obstante, se identificaron oportunidades de mejora relacionadas con visualización del solver, validaciones numéricas avanzadas y manejo detallado de errores.

---
