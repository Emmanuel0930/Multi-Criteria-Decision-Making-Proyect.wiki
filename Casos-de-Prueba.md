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

# Caso de Prueba CP-11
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
