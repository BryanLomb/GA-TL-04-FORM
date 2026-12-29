# Distribución grupal — GA-TL-04

**Actividad:** Taller: esquema de fragmentación y replicación de BDD  
**Modalidad:** Grupal (4 integrantes)  
**Integrantes:** G, L, M y R  
**Fecha límite:** sábado 2 de enero de 2027, 23:59  
**Carácter:** Formativo

## 1. Distribución de actividades

La asignación busca equilibrar el trabajo técnico, la investigación, la documentación y la participación individual durante varias jornadas. Cada integrante es responsable de desarrollar y documentar su propio apartado.

### Integrante M — Consultas y escrituras frecuentes

**Punto 1 de la actividad.**

- Analizar las dos tablas principales del proyecto.
- Identificar tres consultas frecuentes por tabla.
- Identificar dos escrituras frecuentes por tabla.
- Estimar la frecuencia de cada operación.
- Identificar los nodos o regiones de origen.
- Justificar las estimaciones realizadas.
- Revisar la compatibilidad de las operaciones con la fragmentación propuesta.
- Investigar referencias bibliográficas y documentar su apartado en LaTeX.

### Integrante G — Fragmentación

**Punto 2 de la actividad.**

- Analizar la estructura de las dos tablas.
- Seleccionar el tipo de fragmentación para cada tabla.
- Definir los predicados o columnas de cada fragmento.
- Demostrar la completitud.
- Demostrar la reconstrucción.
- Demostrar la disyunción según el tipo de fragmentación.
- Validar el diseño con las operaciones frecuentes identificadas.
- Investigar referencias bibliográficas y documentar su apartado en LaTeX.

### Integrante R — Asignación y replicación

**Punto 3 de la actividad.**

- Analizar las posibles configuraciones de nodos.
- Definir la ubicación de cada fragmento.
- Determinar la cantidad de réplicas.
- Seleccionar la replicación síncrona o asíncrona.
- Definir el comportamiento ante la caída del nodo líder.
- Analizar la recuperación del nodo y la continuidad del sistema.
- Validar la estrategia con el diseño de fragmentación.
- Investigar referencias bibliográficas y documentar su apartado en LaTeX.

### Integrante L — CAP, PACELC y diagrama

**Puntos 4 y 5 de la actividad.**

- Analizar las necesidades de consistencia y disponibilidad del negocio.
- Determinar las prioridades ante una partición de red.
- Determinar las prioridades en condiciones normales.
- Justificar las decisiones para ambas tablas.
- Elaborar la tabla comparativa de CAP y PACELC.
- Diseñar el diagrama de distribución de fragmentos y réplicas.
- Validar el diagrama con las propuestas de los demás integrantes.
- Investigar referencias bibliográficas y documentar su apartado en LaTeX.

## 2. Planificación de trabajo por días

Se establecen cuatro jornadas efectivas de trabajo, dejando el 1 de enero libre por el feriado.

| Fecha | M | G | R | L |
|---|---|---|---|---|
| **29 dic. 2026** | Análisis de tablas y operaciones. | Análisis de estructura y alternativas de fragmentación. | Análisis de nodos y alternativas de replicación. | Análisis del negocio, CAP y PACELC. |
| **30 dic. 2026** | Definición de consultas, escrituras y frecuencias. | Diseño de fragmentos y predicados. | Diseño de asignación y replicación. | Definición de prioridades y diseño preliminar del diagrama. |
| **31 dic. 2026** | Validación de operaciones y documentación. | Demostración de las reglas y documentación. | Comportamiento ante fallos y documentación. | Justificaciones, diagrama y documentación. |
| **1 ene. 2027** | Feriado | Feriado | Feriado | Feriado |
| **2 ene. 2027** | Correcciones e integración. | Correcciones e integración. | Correcciones e integración. | Correcciones e integración. |

Todos los integrantes comienzan desde la primera jornada, trabajando sobre acuerdos preliminares y coordinando las decisiones conforme avanza el diseño. No es necesario esperar a que un integrante termine por completo su apartado para comenzar el siguiente.

## 3. Responsabilidades compartidas

Correspondientes a los puntos 6, 7 y 8 de la actividad:

- Seleccionar conjuntamente las dos tablas principales antes de iniciar el diseño.
- Documentar individualmente los apartados asignados.
- Incorporar referencias bibliográficas en formato IEEE mediante `biblatex`, con un mínimo de tres referencias para el documento grupal.
- Realizar commits propios durante cada jornada de trabajo, reflejando avances reales.
- Completar la tabla de aportes individuales.
- Elaborar la declaración de uso de inteligencia artificial.
- Revisar y compilar el documento final de 2 a 3 páginas en `/docs/tl04/` del repositorio.
- Preparar el PDF de una sola página para el SGA, con los datos identificativos del equipo y la URL completa del repositorio en una sola línea.

## 4. Equilibrio de la distribución

| Criterio | M | G | R | L |
|---|:---:|:---:|:---:|:---:|
| Análisis técnico | Sí | Sí | Sí | Sí |
| Diseño | Sí | Sí | Sí | Sí |
| Validación | Sí | Sí | Sí | Sí |
| Investigación bibliográfica | Sí | Sí | Sí | Sí |
| Documentación LaTeX | Sí | Sí | Sí | Sí |
| Commits individuales | Sí | Sí | Sí | Sí |
| Jornadas de trabajo | 4 | 4 | 4 | 4 |

Ningún integrante será responsable exclusivamente de documentar el trabajo de los demás. Cada persona debe contribuir técnicamente, documentar sus avances y dejar evidencia de su participación mediante sus propios commits.
