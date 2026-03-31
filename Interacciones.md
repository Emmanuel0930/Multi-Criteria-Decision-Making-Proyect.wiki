# Informe de reunión - 4/02/2026

En la reunión se habló principalmente sobre cómo debemos enfocar el modelo multicriterio del proyecto y qué es lo mínimo que debe tener el prototipo en esta primera versión.

Primero, el profesor explicó que para el prototipo no es necesario trabajar con datos reales validados por expertos. Podemos usar valores y pesos supuestos (por ejemplo 50%, 30%, 10%, etc.), ya que en esta etapa lo importante es demostrar que el modelo funciona correctamente. Más adelante, si el proyecto creciera, esos valores sí podrían ser definidos por expertos externos.

También se habló sobre cómo funcionan los modelos de toma de decisiones. Se mencionó que hay formas simples de hacerlo, como asignar puntajes a cada variable y multiplicarlos por su peso (algo parecido a cómo se calculan las notas en la universidad). Sin embargo, el profesor recomendó que la primera versión del sistema implemente AHP clásico (Analytic Hierarchy Process), ya que es un método más estructurado, muy usado en proyectos de energía y toma de decisiones.

Otro punto importante fue que el sistema debe ser escalable y editable. Esto significa que en el futuro se deben poder agregar nuevos criterios sin tener que cambiar toda la lógica del sistema. Por ejemplo, si más adelante aparece una nueva variable relevante, el sistema debería permitir incluirla fácilmente en el modelo.

El profesor también aclaró que no debemos cerrarnos únicamente a un tipo específico de aplicación. Aunque actualmente estamos trabajando con energía, el enfoque real del proyecto es multicriterio + sistemas de información geográfica + toma de decisiones. Este mismo modelo podría aplicarse a agricultura, gestión de residuos, infraestructura, entre otros.

Finalmente, se dejó clara la línea base mínima del producto (versión 0.1):

* Implementar AHP clásico.

* Pasar el modelo matemático a código propio.

* Hacer el sistema escalable.

* Mostrar los resultados en un mapa.

* Utilizar hexágonos H3 para la visualización territorial.

En conclusión, el objetivo principal en esta etapa es construir un prototipo funcional que aplique correctamente el modelo AHP y lo visualice en un mapa con H3, asegurando que el sistema sea flexible para futuras mejoras.

## Evidencia

<img src="https://github.com/user-attachments/assets/b66117a8-3766-428e-af82-5d4aabe6b272" width="500">

<img src="https://github.com/user-attachments/assets/99330240-8cb6-4a67-9872-56137058a658" width="500">

<img src="https://github.com/user-attachments/assets/6c42535a-facb-4f85-8c17-957d25a6f31f" width="500">

# Reunion Nº2
- Fecha: 04/03/2026
- Hora: 1pm
- Lugar / Medio: Reunion de meet
- Participantes: Felipe Zapata, Juan Diego, Mateo Sepúlveda, Erick Guerrero, Andrés Toro, Fabian Buriticá
- Objetivo de la reunión: Asentar las bases del proyecto y dar mayor guía a lo que se tenia pensado

En esta reunion se volvieron a revisar todos los algoritmos que se tenían para realizar un análisis multi-criterio, con ayuda de Felipe y Juan Diego. Nos dieron una guía sobre como hacer un algoritmo innovador y que sea base para nuestro proyecto, además allí firmamos acuerdos de confidencialidad por ciertos temas de investigación. Después de la reunion, nuestro grupo se quedo planeando el algoritmo y decidimos hacer una combinación entre un algoritmo tradicional como el de combinación lineal ponderada (WLC) y usar un método de machine learning llamado random forest para calcular los pesos que le íbamos a poner a cada criterio del algoritmo.

# Reunion Nº3
- Fecha: 12/03/2026
- Hora: 4pm
- Lugar / Medio: Reunion de Teams
- Participantes: Felipe Zapata, Juan Diego, Mateo Sepúlveda, Erick Guerrero, Andrés Toro, Fabian Buriticá, Emmanuel Alvarez 
- Objetivo de la reunión: Mostrar la implementación del WLC y del mapa creado; escuchar el feedback

Allí Felipe nos hizo la aclaración de que es muy interesante esta forma de usar machine learning para aprender de los datos, pero como es un proyecto de investigación tal vez no era el enfoque que necesitaban además, no era deseable que a ciertas características se les asignara un peso por medio del random forest; por tanto nos sugirió que de momento implementáramos el algoritmo AHP (analytic hierarchy process), además nos pidió aumentar el nivel de hexágonos a analizar

# Reunion Nº4
- Fecha: 19/03/2026
- Hora: 4pm
- Lugar / Medio: Reunion de Teams
- Participantes: Felipe Zapata, Juan Diego, Mateo Sepúlveda, Erick Guerrero, Andrés Toro, Fabian Buriticá, Emmanuel Alvarez 
- Objetivo de la reunión: Mostrar la implementación del algoritmo AHP y características visuales del sistema; escuchar el feedback

En este momento Felipe nos propone 2 caminos para el sprint 1, el primero: irnos por un lado mas backend e innovar en el algoritmo de análisis multicriterio o el segundo: mejorar el output y la visualización del programa, sugiriéndonos poner en una segunda capa un mapa; para poder saber en que lugar estoy ubicado del mapa además de agregar un distintivo a cada hexágono, no solo por su id sino tambien por su divipola que es el id propio que tiene Colombia para estos hexágonos dependiendo del municipio al que pertenezcan. Nosotros en conversaciones posteriores decidimos elegir este segundo camino y agregarle un reto mas y es aumentar la resolución H3 a 7; por tanto nuestro proyecto pasaría de calcular 30.000 hexágonos a mas de 200.000 hexágonos lo cual es un incremento en el costo computacional del sistema






