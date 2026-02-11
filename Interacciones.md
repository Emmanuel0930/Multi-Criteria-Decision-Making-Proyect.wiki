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

