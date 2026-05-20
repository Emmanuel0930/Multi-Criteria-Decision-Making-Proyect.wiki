# Sprint 3 – Plan de Trabajo y Entregables Finales

# 1. Plan de Negocios – Versión Final

## 1.1 Conclusión de Viabilidad del Proyecto

### ¿Es viable el proyecto?

Sí. El proyecto es técnica, económica y comercialmente viable.

### Justificación

- Existe una necesidad real de herramientas para análisis de localización.
- Reduce tiempos y costos de evaluación territorial.
- Integra criterios técnicos, ambientales y socioeconómicos.
- Puede aplicarse a proyectos eólicos, solares, industriales y logísticos.
- Utiliza tecnologías abiertas y escalables.

### ¿Qué se requiere para hacerlo realidad?

- Infraestructura en la nube.
- Actualización periódica de datos geoespaciales.
- Integración con fuentes oficiales.
- Equipo de soporte técnico.
- Licenciamiento SaaS.

---

# 2. Resultados de Pruebas de Usabilidad

[[Casos-de-Prueba|Casos de Prueba]]

---

# 3. Manual de Usuario

# Manual de Usuario

## Introducción

El sistema **Multi-Criteria Decision Making (MCDM)** es una aplicación web interactiva diseñada para apoyar la selección de ubicaciones óptimas para proyectos de infraestructura, como parques eólicos, mediante técnicas de análisis multicriterio y visualización geoespacial.

La plataforma integra métodos de toma de decisiones, permitiendo evaluar múltiples criterios meteorológicos, técnicos y ambientales sobre un mapa interactivo.

---

# Objetivo del Sistema

El objetivo de la aplicación es identificar las zonas con mayor idoneidad para la instalación de proyectos, asignando una puntuación entre 0 y 10 a cada cuadrícula del territorio analizado.

---

# Requisitos del Sistema

## Navegador Compatible

- Google Chrome (recomendado)
- Mozilla Firefox
- Microsoft Edge
- Safari

## Conexión a Internet

Se requiere conexión a internet para acceder a la aplicación y cargar los mapas base.

---

# Acceso a la Aplicación

La aplicación está disponible en el siguiente enlace:

URL.....

---

# Interfaz Principal

La aplicación está compuesta por tres secciones principales:

1. **Panel Izquierdo:** Configuración de criterios y pesos.
2. **Mapa Central:** Visualización geoespacial de resultados.
3. **Panel Derecho:** Información detallada de la cuadrícula seleccionada.

---

# Funcionalidades Principales

- Selección del método multicriterio.
- Visualización de criterios y ponderaciones.
- Ejecución del análisis.
- Mapa interactivo con resultados.
- Consulta de métricas por cuadrícula.
- Ranking de mejores ubicaciones.
- Creación de grupos de cuadrículas.
- Cambio de mapa base.

---

# Guía Paso a Paso

## 1. Seleccionar el Método Multicriterio

En la parte superior de la interfaz se encuentra un menú desplegable donde puede seleccionarse el método de análisis.


---

## 2. Ejecutar el Análisis

Presione el botón "Cargar" para procesar la información y visualizar las puntuaciones de idoneidad en el mapa.

---

## 3. Explorar el Mapa

Utilice las siguientes herramientas:

- Zoom (+ / -)
- Arrastrar con el mouse
- Cambio de capa base

Mapas disponibles:

- CartoDB Positron
- OpenStreetMap
- Carto Dark

---

## 4. Interpretar los Resultados

Cada hexágono representa una unidad territorial evaluada.

### Escala de Puntuación

| Rango | Interpretación |
|------|------|
| 0 – 2 | Muy baja idoneidad |
| 2 – 4 | Baja idoneidad |
| 4 – 6 | Idoneidad media |
| 6 – 8 | Alta idoneidad |
| 8 – 10 | Muy alta idoneidad |

### Colores

- Rojo: Menor idoneidad.
- Amarillo: Idoneidad media.
- Verde: Mayor idoneidad.

---

## 5. Consultar Detalles de una Cuadrícula

Haga clic sobre cualquier hexágono para visualizar:

- Municipio
- Departamento
- Código DIVIPOLA
- Velocidad del viento
- Pendiente
- Distancia a red eléctrica
- Distancia a vías
- Área protegida
- Riesgo de conflicto
- Puntuación final

---

## 6. Revisar el Top-10 de Candidatos

En el panel derecho se muestran las diez cuadrículas con mayor puntuación de idoneidad.

---

## 7. Crear un Grupo de Cuadrículas

### Pasos

1. Seleccione una o varias cuadrículas.
2. Ingrese un nombre para el grupo.
3. Presione **Crear grupo**.
4. El grupo quedará registrado en la sección correspondiente.

### Ejemplos de nombres

- Zonas Prioritarias
- Sitios Potenciales
- Top Antioquia

---

## 8. Salir de un Grupo

Presione el botón **Salir del Grupo** para finalizar la agrupación actual.

---

# Descripción de los Criterios

## A. Meteorológicos (45%)

- Velocidad del viento (25%)
- Densidad del aire (10%)
- Índice de turbulencia (10%)

## B. Técnicos y Suelo (35%)

- Cercanía a red eléctrica (15%)
- Pendiente máxima (10%)
- Accesibilidad vial (5%)
- Capacidad portante del suelo (5%)

## C. Socio-Ambientales (20%)

- Riesgo de conflicto (10%)
- Uso del suelo (10%)
- Zonas protegidas (criterio excluyente)

---

# Restricciones Excluyentes

Las zonas catalogadas como áreas protegidas son automáticamente descartadas del análisis, independientemente de los demás criterios.

---

# Recomendaciones de Uso

- Utilice una conexión estable a internet.
- Espere a que el análisis finalice antes de interactuar con el mapa.
- Revise la puntuación y los criterios antes de tomar decisiones.
- Utilice la agrupación para organizar sitios de interés.

---

# Solución de Problemas

## El mapa no carga

- Verifique la conexión a internet.
- Recargue la página.
- Cambie de navegador.

## No aparecen resultados

- Presione nuevamente el botón **Cargar**.

## No se muestran detalles

- Haga clic directamente sobre un hexágono.

---

- Versión: 1.0
- Fecha: 20/05/2026

---

# 4. Despliegue de la Aplicación

---

# 5. Desarrollo del Producto Final

## 5.1 Cumplimiento Funcional del Sprint 3

### Funcionalidades Implementadas

- Método AHP + WLC.
- Ponderación jerárquica.
- Restricciones excluyentes.
- Visualización geoespacial con Leaflet.
- Malla hexagonal H3.
- Panel de métricas.
- Ranking Top-10.
- Agrupación de cuadrículas.
- Casos de prueba documentados.
- Interfaz Apropiada.

---

## 5.2 Gestión Técnica

### Repositorio
- Código fuente completo.
- Commits descriptivos.
- README actualizado.

### Calidad de Código
- Arquitectura modular.
- Código limpio y mantenible.
- Separación entre lógica y visualización.

---

## 5.3 Backlog y Ceremonias

### Ceremonias Realizadas

<img width="715" height="371" alt="image" src="https://github.com/user-attachments/assets/d2e9588d-44bb-4f70-ac26-5b12bdc349dd" />


### Backlog
Se cumplieron 22 de 25 historias de usuario planeadas para el proyecto.

---