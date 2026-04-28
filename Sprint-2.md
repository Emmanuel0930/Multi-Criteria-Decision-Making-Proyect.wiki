<html>
<body>
<!--StartFragment--><h1 data-section-id="1mikd4b" data-start="331" data-end="362">📊 Caso de Negocio – Sprint 2</h1>
<h2 data-section-id="1j9hbuh" data-start="364" data-end="378">4. Finanzas</h2>
<h3 data-section-id="1dvo4mu" data-start="380" data-end="412">💰 Presupuesto Pre-Operación</h3>
<p data-start="414" data-end="599">El proyecto se desarrolla en un entorno académico utilizando Python. Los valores presentados corresponden a una estimación del esfuerzo técnico y recursos necesarios para el desarrollo.</p>
<div class="TyagGW_tableContainer"><div tabindex="-1" class="group TyagGW_tableWrapper flex flex-col-reverse w-fit">

Rubro | Unidad | Costo Unitario | Cantidad | Subtotal
-- | -- | -- | -- | --
Desarrollo de algoritmos | Hora | 25.000 COP | 120 | 3.000.000 COP
Pruebas y validación | Hora | 20.000 COP | 40 | 800.000 COP
Equipos personales | Uso | 0 COP | 5 | 0 COP
Licencias / activos digitales | Uso | 0 COP | 1 | 0 COP
Transporte | Jornada | 15.000 COP | 5 | 75.000 COP
Registro de propiedad intelectual | N/A | 0 COP | 0 | 0 COP
Publicidad | N/A | 0 COP | 0 | 0 COP
TOTAL |   |   |   | 3.875.000 COP


<html>
<body>
<!--StartFragment--><h3 data-section-id="spip4" data-start="1169" data-end="1203">📈 Presupuesto de la Operación</h3>
<p data-start="1205" data-end="1322">Debido a que el sistema es utilizado únicamente por los integrantes del equipo, no presenta costos operativos reales.</p>
<h4 data-start="1324" data-end="1353">Costos Fijos (mensuales)</h4>
<div class="TyagGW_tableContainer"><div tabindex="-1" class="group TyagGW_tableWrapper flex flex-col-reverse w-fit">

Rubro | Valor mensual
-- | --
Infraestructura | 0 COP
Hosting | 0 COP
Mantenimiento | 0 COP

</div></div><!--EndFragment-->
</body>
</html>



<html>
<body>
<!--StartFragment--><h2 data-section-id="1xdpl1k" data-start="1647" data-end="1660">Riesgos</h2>
<h3 data-section-id="1c6r2h1" data-start="1662" data-end="1690">⚠️ Inventario de Riesgos</h3>
<div class="TyagGW_tableContainer"><div tabindex="-1" class="group TyagGW_tableWrapper flex flex-col-reverse w-fit">

Código | Riesgo | Descripción
-- | -- | --
R1 | Inconsistencia en AHP | La matriz de comparación puede generar valores inconsistentes
R2 | Sobreajuste del Random Forest | El modelo puede ajustarse demasiado a los datos de entrenamiento
R3 | Integración del modelo híbrido | Fallos al conectar BWM con PROMETHEE
R4 | Datos inválidos | Ingreso incorrecto de pesos o criterios
R5 | Descoordinación del equipo | Retrasos por falta de sincronización

</div></div><!--EndFragment-->
</body>
</html>



<html>
<body>
<!--StartFragment--><h3 data-section-id="10k659c" data-start="2187" data-end="2226">📊 Matriz de Probabilidad e Impacto</h3>
<div class="TyagGW_tableContainer"><div tabindex="-1" class="group TyagGW_tableWrapper flex flex-col-reverse w-fit">

Probabilidad \ Impacto | Despreciable | Marginal | Moderado | Crítico | Catastrófico
-- | -- | -- | -- | -- | --
Seguro |   |   | R4 |   |  
Muy probable |   | R5 |   |   |  
Posible |   |   | R1 | R3 |  
Poco probable |   |   | R2 |   |  
Raro |  

</div></div><!--EndFragment-->
</body>
</html>



<html>
<body>
<!--StartFragment--><h3 data-section-id="qlssm6" data-start="2564" data-end="2582">👥 Matriz RACI</h3>
<div class="TyagGW_tableContainer"><div tabindex="-1" class="group TyagGW_tableWrapper flex flex-col-reverse w-fit">

Actividad | Product Owner | Scrum Master | Tech Lead | Desarrolladores
-- | -- | -- | -- | --
Identificar riesgos | A | R | C | I
Analizar riesgos | C | R | A | I
Mitigar riesgos | I | R | A | C

</div></div><!--EndFragment-->
</body>
</html>



<html>
<body>
<!--StartFragment--><h3 data-section-id="xr4h9c" data-start="2851" data-end="2884">🛡️ Estrategias de Mitigación</h3>
<div class="TyagGW_tableContainer"><div tabindex="-1" class="group TyagGW_tableWrapper flex flex-col-reverse w-fit">

Riesgo | Estrategia
-- | --
R1 | Validar índice de consistencia (CR)
R2 | Aplicar validación cruzada
R3 | Realizar pruebas de integración
R4 | Validaciones estrictas en entrada
R5 | Seguimiento mediante reuniones periódicas

</div></div><!--EndFragment-->
</body>
</html>



<html>
<body>
<!--StartFragment--><h1 data-section-id="jr1cbw" data-start="3155" data-end="3194">👤 Protocolo de Pruebas de Usabilidad</h1>
<p data-start="3196" data-end="3269">Las pruebas serán realizadas internamente por los integrantes del equipo.</p>
<hr data-start="3271" data-end="3274">
<h3 data-section-id="qty9p2" data-start="3276" data-end="3286">Tareas</h3>
<div class="TyagGW_tableContainer"><div tabindex="-1" class="group TyagGW_tableWrapper flex flex-col-reverse w-fit">

Tarea | Descripción
-- | --
Ingreso de criterios | Registrar variables de decisión
Asignación de pesos | Ejecutar AHP
Predicción | Ejecutar Random Forest
Ranking final | Aplicar BWM-PROMETHEE

</div></div>
<!--EndFragment-->
</body>
</html>



<html>
<body>

<div class="TyagGW_tableContainer"><div tabindex="-1" class="group TyagGW_tableWrapper flex flex-col-reverse w-fit">

Hipótesis
--
El usuario podrá ejecutar el flujo completo sin ayuda
Los resultados serán comprensibles
El sistema reducirá errores manuales

</div></div><!--EndFragment-->
</body>
</html>





<html>
<body>
<!--StartFragment--><h3 data-section-id="qvt8pz" data-start="3706" data-end="3733">Preguntas de Evaluación</h3>
<div class="TyagGW_tableContainer"><div tabindex="-1" class="group TyagGW_tableWrapper flex flex-col-reverse w-fit">

Pregunta | Métrica
-- | --
¿El sistema fue fácil de usar? | Escala 1-5
¿Se cometieron errores? | Número de errores
¿Los resultados fueron claros? | Escala 1-5

</div></div><!--EndFragment-->
</body>
</html>




<html>
<body>
<!--StartFragment--><h1 data-section-id="171v0i9" data-start="3930" data-end="3966">🧪 Pruebas Automáticas de Software</h1>
<div class="TyagGW_tableContainer"><div tabindex="-1" class="group TyagGW_tableWrapper flex flex-col-reverse w-fit">

Funcionalidad | Tipo de Prueba | Justificación
-- | -- | --
Cálculo AHP | Unitaria | Verificar pesos y consistencia
Modelo Random Forest | Validación / Unitaria | Evaluar precisión
BWM-PROMETHEE | Integración | Validar funcionamiento conjunto
Validación de datos | Unitaria | Evitar errores
Flujo completo | Integración | Validar ejecución general

</div></div><!--EndFragment-->
</body>
</html>



</div></div>
<hr data-start="4376" data-end="4379">
<h1 data-section-id="1u30sm3" data-start="4381" data-end="4411">💻 Desarrollo MVP – Sprint 2</h1>
<h2 data-section-id="dys65s" data-start="4413" data-end="4440">✔ Cumplimiento funcional</h2>
<p data-start="4442" data-end="4510">Durante el Sprint 2 se implementaron las siguientes funcionalidades:</p>
<ul data-start="4512" data-end="4732">
<li data-section-id="1i0697o" data-start="4512" data-end="4554">
Algoritmo AHP para asignación de pesos
</li>
<li data-section-id="1oe84n" data-start="4555" data-end="4604">
Modelo Random Forest para análisis predictivo
</li>
<li data-section-id="p2893n" data-start="4605" data-end="4637">
Modelo híbrido BWM-PROMETHEE
</li>
<li data-section-id="3os112" data-start="4638" data-end="4690">
Procesamiento de datos ingresados por el usuario
</li>
<li data-section-id="qn67yj" data-start="4691" data-end="4732">
Generación de ranking de alternativas
</li>
</ul>
<hr data-start="4734" data-end="4737">
<h2 data-section-id="1041n3b" data-start="4739" data-end="4775">⚙️ Gestión técnica del desarrollo</h2>
<p data-start="4777" data-end="4820">El desarrollo técnico se gestionó mediante:</p>
<ul data-start="4822" data-end="5016">
<li data-section-id="1ghwh0l" data-start="4822" data-end="4857">
Control de versiones con GitHub
</li>
<li data-section-id="1i39fep" data-start="4858" data-end="4902">
Trabajo colaborativo entre 5 integrantes
</li>
<li data-section-id="105phst" data-start="4903" data-end="4935">
Uso de ramas para desarrollo
</li>
<li data-section-id="1top46w" data-start="4936" data-end="4970">
Pull requests para integración
</li>
<li data-section-id="vgbwpf" data-start="4971" data-end="5016">
Organización modular del código en Python
</li>
</ul>
<hr data-start="5018" data-end="5021">
<h1 data-section-id="1w4y4l0" data-start="5023" data-end="5038">📂 Evidencias</h1>



<img src="https://github.com/user-attachments/assets/bf98e9aa-c62d-4acb-b47c-9e2f1e19f422" width="400">



</body>
</html>