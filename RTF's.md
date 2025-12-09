# Revisiones Técnicas Formales

En este apartado se incluyen las **Revisiones Técnicas Fornmales (RTF)** realizadas por el equipo responsable de LogBait (equipo *ThatWasEpic*) al resto de proyectos realizados por los otros equipos del mismo grupo de la asignatura Ingeniería del Software I.

---

## Revisión Técnica Formal (RTF) — Sprints

**Proyecto:** Veneris  
**Revisor técnico:** LogBait  
**Fecha:** 10/11/2025  
**Norma de referencia:** Tema 5  

### Propósito

Evaluar la calidad del proceso de planificación, desarrollo y documentación de los Sprint 1, 2 y 3, verificando su conformidad con los principios de Garantía de Calidad del Software (Tema 5) y las buenas prácticas de ingeniería de software.  
El objetivo principal es determinar si el sprint cuenta con una planificación técnica adecuada, productos correctamente definidos y trazabilidad suficiente para continuar el ciclo de desarrollo.

### Sprint 1

#### 1. Productos revisados
- Product Backlog (Sprint 1): conjunto de historias de usuario creadas en GitHub, clasificadas por tamaño estimado y prioridad.  
- Sprint Review y Retrospective: registro textual de revisión y reflexión del equipo.  
- Repositorio GitHub: estructura de *issues* empleada como soporte de planificación.  

**Observación:** no se ha documentado el plan del sprint en la wiki del proyecto; la planificación se encuentra únicamente reflejada mediante *issues* en GitHub.

#### 2. Participantes y roles

| Rol | Participante | Descripción |
|-----|---------------|-------------|
| Productor | Equipo de desarrollo del grupo Veneris | Crea las historias de usuario y configura el repositorio. |
| Revisores | Compañeros designados o miembros del equipo LogBait | Evalúan los productos con base en los estándares. |
| Registrador | Joan Roca | Registra las conclusiones. |

#### 3. Procedimiento de revisión
Se ha seguido el procedimiento definido en el Tema 5:
1. Identificación de los productos a revisar.  
2. Análisis de cumplimiento frente a criterios de calidad y documentación.  
3. Elaboración de una lista de comprobación (*checklist*).  
4. Registro de hallazgos, no conformidades y recomendaciones.  
5. Determinación del resultado (aceptado, aceptado con cambios o rechazado).

#### 4. Lista de comprobación técnica

| Criterio | Resultado | Observaciones |
|-----------|-------------|---------------|
| Existencia de planificación formal documentada (wiki o documento) | ❌ | No existe plan en la wiki; la planificación se limita a los *issues* del backlog. |
| Definición de historias de usuario | ✅ | Se han creado y descrito en formato “Como usuario quiero...”. |
| Priorización y estimación de tareas | ✅ | Cada historia tiene tamaño (XS–XL) y prioridad (MH–CH). |
| Asignación de responsables | ✅ | Los *issues* muestran asignación de desarrolladores. |
| Criterios de aceptación documentados | ⚠️️ | No se especifican criterios de aceptación verificables en todas las historias. |
| Control de avance y estados (*To-Do, Done*) | ✅ | Se emplea correctamente el flujo de estados en GitHub. |
| Revisión y retrospectiva formal | ⚠️️ | Se realizan, pero sin vincular a resultados visibles. |
| Trazabilidad y documentación de decisiones | ❌ | No hay actas ni registros de seguimiento en la wiki. |

#### 5. Hallazgos principales
1. Planificación informal: la planificación no está recogida en un documento o página de la wiki.  
2. Buena estructuración del backlog: se evidencia esfuerzo por clasificar y priorizar historias.  
3. Falta de criterios de aceptación.  
4. Ausencia de métricas y seguimiento SQA.  
5. Revisión retrospectiva básica, sin responsables ni acciones detalladas.

#### 6. Conclusiones
El Sprint 1 cumple **parcialmente** los requisitos de una planificación formal.  
Se acepta el sprint **con modificaciones**, condicionando su validación a la creación de un documento o wiki de planificación.

#### 7. Acciones correctivas recomendadas
1. Documentar en la wiki del proyecto el plan de sprint (objetivos, tareas, responsables y criterios de aceptación).  
2. Integrar una lista de comprobación para las futuras revisiones.  
3. Estandarizar la redacción de las historias de usuario (formato, prioridad, criterios de éxito).

#### 8. Decisión final

**Resultado de la revisión:** ✅ *Aceptado con modificaciones.*

### Sprint 2

#### 1. Productos revisados
- Sprint 2 Goal, Review y Retrospective.  
- Backlog del Sprint 2 (issues en GitHub).  
- Repositorio GitHub con ramas y commits.  

**Observación:** la planificación está más estructurada que en el Sprint 1, pero sigue sin estar formalizada en la wiki.

#### 2. Participantes y roles

| Rol | Participante | Descripción |
|-----|---------------|-------------|
| Productor | Equipo Veneris | Implementación de funcionalidades, backlog y documentación. |
| Revisores | LogBait | Analizan el cumplimiento de estándares. |
| Registrador | Joan Roca | Recoge hallazgos y conclusiones. |

#### 3. Procedimiento de revisión
1. Análisis del backlog y del informe de sprint.  
2. Evaluación de planificación, ejecución y revisión.  
3. Identificación de no conformidades y mejoras.  
4. Elaboración de informe con checklist y conclusiones.

#### 4. Lista de comprobación técnica

| Criterio | Resultado | Observaciones |
|-----------|-------------|---------------|
| Planificación documentada | ⚠️ | Sigue sin formalizarse en la wiki; solo como *issues*. |
| Definición del objetivo del sprint | ⚠️ | Objetivo no descrito claramente. |
| Asignación de tareas y responsables | ✅ | Todas las tareas están asignadas con estados. |
| Uso del kanban y control de avance | ✅ | Correcto uso del tablero. |
| Adecuación de tamaño y prioridad | ⚠️ | Algunas historias eran demasiado grandes. |
| Gestión de riesgos | ✅ | Documento de riesgos elaborado. |
| Medición de capacidad y estimación | ⚠️ | Aún en proceso de mejora. |
| Cumplimiento de objetivos | ✅ | Arquitectura básica y login funcional. |
| Análisis de retrospectiva | ✅ | Identificación clara de mejoras. |
| Documentación del sprint | ⚠️ | Correcta en contenido, pero sin vinculación con avances reales. |

#### 5. Hallazgos principales
1. Avance significativo respecto al Sprint 1.  
2. Mejor organización y uso activo de GitHub.  
3. Persisten carencias documentales.  
4. Problemas de estimación temporal.  
5. Mejoras en gestión de riesgos.

#### 6. Conclusiones
El Sprint 2 muestra **una evolución positiva**.  
Se observan mejoras organizativas y prácticas ágiles, pero la documentación formal sigue siendo insuficiente.

**Resultado:** ✅ *Aceptado con pequeñas observaciones.*

#### 7. Acciones correctivas recomendadas
1. Incorporar en la wiki un plan formal con objetivos, tareas y responsables.  
2. Desglosar historias grandes en subtareas.

### Sprint 3

#### 1. Productos revisados
- Sprint Goal, Review y Retrospective (en desarrollo).  
- Backlog del Sprint 3 en GitHub (sub-issues y progreso).  
- Sistema de control de versiones (commits, ramas activas).  

**Observación:** se aprecia mejor organización y uso intensivo de GitHub; sprint aún en desarrollo.

#### 2. Participantes y roles

| Rol | Participante | Descripción |
|-----|---------------|-------------|
| Productor | Veneris | Implementación de nuevas funcionalidades y gestión del sprint. |
| Revisores | LogBait | Evalúan cumplimiento de buenas prácticas. |
| Registrador | Joan Roca | Registra observaciones. |

#### 3. Procedimiento de revisión
1. Análisis de entregables y backlog en curso.  
2. Registro de hallazgos y recomendaciones.  
3. Evaluación intermedia pendiente de cierre.

#### 4. Lista de comprobación técnica

| Criterio | Resultado | Observaciones |
|-----------|-------------|---------------|
| Planificación formal documentada | ✅ | Planificación visible en GitHub y wiki. |
| Definición de objetivos del sprint | ✅ | Objetivos concretos y alcanzables (chat, scroll, interfaz). |
| Asignación de tareas y seguimiento | ✅ | Tareas bien distribuidas con subtareas. |
| Uso del kanban y control del progreso | ✅ | Excelente uso de GitHub Projects. |
| Cumplimiento de objetivos | ⚠️ | Algunas funcionalidades en progreso. |
| Gestión de calidad y pruebas unitarias | ⚠️ | Ausencia de pruebas unitarias. |
| Gestión de riesgos | ✅ | Riesgos actualizados y realistas. |
| Comunicación del equipo | ⚠️ | Falta de coordinación; se propone *daily meetings*. |
| Documentación de retrospectiva | ✅ | Retrospectiva detallada y realista. |

#### 5. Hallazgos principales
1. Gran mejora organizativa y técnica.  
2. Avances en funcionalidades (chat, registro, interfaz).  
3. Falta de pruebas unitarias.  
4. Comunicación interna insuficiente.  
5. Gestión de riesgos adecuada.

#### 6. Conclusiones
El Sprint 3 presenta un desarrollo **sólido y coherente** con los objetivos planteados.  
Se aprecia progreso en madurez técnica, aunque deben reforzarse el control de calidad y la documentación.

**Resultado provisional:** ✅ *Aceptado (en desarrollo).*

#### 7. Acciones correctivas recomendadas
1. Implementar pruebas unitarias y de control de calidad.  
2. Consolidar reuniones diarias y de seguimiento semanal.

---

## Revisión Técnica Formal (RTF) — Gestión de Riesgos

**Proyecto revisado:** Feudalia  
**Equipo responsable:** LogBait  
**Norma de referencia:** Tema 5 – Garantía de Calidad del Software  

### Propósito

Evaluar la **calidad**, **exhaustividad** y **coherencia** del documento de **Reducción, Supervisión y Gestión de Riesgos** del proyecto *Feudalia*.  
El objetivo es determinar si los riesgos han sido correctamente **identificados**, **analizados** y **gestionados** según el Plan RSGR, verificando la existencia de:

- Estrategias de mitigación  
- Mecanismos de supervisión  
- Planes de contingencia  

Estos deben estar bien definidos y ser aplicables durante todo el desarrollo del videojuego.

### Evaluación técnica

| **Criterio** | **Resultado** | **Ejemplo / Observación** |
|---------------|---------------|-----------------------------|
| **Identificación de riesgos** | Correcta | Se describen 7 riesgos principales con probabilidad, severidad y nivel de riesgo. |
| **Claridad en las descripciones** | Correcta | Cada riesgo se acompaña de una explicación contextualizada y alineada con la naturaleza del proyecto. |
| **Estrategias de reducción** | Adecuadas | Se proponen acciones preventivas específicas (*code review*, *backlog* dinámico, uso de *frameworks*, etc.). |
| **Supervisión y control** | Parcialmente correcta | Se definen mecanismos de control y seguimiento, pero no se especifican métricas cuantitativas ni frecuencia estandarizada. |
| **Planes de gestión o contingencia** | Correctos | Incluyen medidas prácticas y realistas para replanificar, redistribuir tareas o simplificar funcionalidades. |
| **Cobertura de riesgos críticos** | Correcta | Todos los riesgos intolerables están documentados y tratados con prioridad alta. |
| **Priorización y trazabilidad** | Parcialmente correcta | No se establece un índice de prioridad explícito ni un registro histórico de riesgos actualizados. |
| **Actualización por sprint** | Incorrecta | No se detalla una revisión formal de riesgos por sprint ni se mencionan indicadores de evolución temporal. |

### Hallazgos principales

- El documento **identifica completamente los riesgos críticos**, pero **no define un procedimiento sistemático de reevaluación**.  
- La **supervisión se describe conceptualmente**, pero faltan métricas concretas o responsables designados por riesgo.  
- Las **medidas de reducción** son realistas, aunque algunas (como uso de IA o complejidad técnica) requieren una planificación más detallada.  
- Los **planes de contingencia** están bien elaborados y priorizan la continuidad del desarrollo (MVP, desactivación temporal, replanificación).  
- La **trazabilidad entre riesgos y tareas del backlog** puede reforzarse.

### Conclusiones

El **plan de gestión de riesgos del proyecto Feudalia** presenta una **estructura sólida y exhaustiva**, abarcando todos los aspectos clave: reducción, supervisión y gestión.  
Los riesgos están bien definidos, las estrategias son coherentes con la naturaleza del proyecto y los mecanismos de mitigación son realistas y aplicables.

> **Recomendación:**  
> Fortalecer la trazabilidad, definir métricas de control objetivas y establecer revisiones periódicas por sprint para mejorar la supervisión continua.

**Resultado de la revisión:** ✅ *Aceptado con modificaciones.*

### Acciones correctivas recomendadas

- Incluir una **matriz de reevaluación de riesgos por sprint**.  
- Definir **indicadores cuantitativos de supervisión** (por ejemplo, frecuencia de incidencias técnicas, retrasos promedio, etc.).  
- **Asignar responsables de control** por cada riesgo identificado.  
- **Vincular los riesgos** con historias de usuario o tareas del *backlog* mediante etiquetas o referencias cruzadas.  
- **Actualizar el plan de riesgos** al cierre de cada sprint con los resultados obtenidos.

---

## Revisión Técnica Formal (RTF) — Historias de usuario

**Proyecto revisado:** Scrabble  
**Equipo responsable:** LogBait  
**Autor:** Sergio López  
**Norma de referencia:** Tema 5 – Garantía de Calidad del Software  

### Propósito

Evaluar la **calidad, coherencia y estructura técnica** de las historias de usuario del proyecto *Scrabble*, verificando su adecuación a las buenas prácticas ágiles y a los principios de Garantía de Calidad del Software.  

El análisis tiene como objetivo determinar si las historias de usuario:  
- Están correctamente estructuradas.  
- Poseen tamaño y alcance adecuados.  
- Incluyen criterios de aceptación verificables.  
- Mantienen trazabilidad con el código y las subtareas.  
- Permiten una evaluación de productividad basada en sprints.  

### Productos revisados

- Issues y subissues etiquetados como **“Historia de usuario”** en el repositorio [UCM-FDI-DISIA/proyectois1-chat-madres](https://github.com/UCM-FDI-DISIA/proyectois1-chat-madres/issues).  
- Backlog general y tablero de progreso del proyecto.  
- Subtareas asociadas a funcionalidades clave (tablero, fichas, turnos, interfaz).  

**Observación:** Las historias están correctamente clasificadas, pero presentan diferencias de tamaño y detalle.  
No se indica a qué sprint pertenece cada historia, lo que dificulta medir la productividad y evolución del equipo.

### Evaluación técnica

| **Criterio** | **Resultado** | **Ejemplo / Observación** |
|---------------|---------------|-----------------------------|
| **Formato de historia de usuario** (Como `<rol>`, quiero `<funcionalidad>`, para `<beneficio>`) | Correcto | Ejemplo adecuado: “Como jugador, quiero colocar fichas en el tablero para formar palabras.” Sin embargo, “Implementar interfaz del juego” carece de rol y beneficio del usuario. |
| **Criterios de aceptación verificables** | Parcialmente correcto | Varias historias se redactan como tareas técnicas (“crear tablero”, “mostrar turno”) sin condiciones de éxito ni validación medible. No se define cómo verificar el color o la posición de las casillas. |
| **Tamaño adecuado (3–8 puntos de historia)** | Incorrecto | Historias como “Implementar interfaz del juego” o “Gestión del tablero” son demasiado amplias. Se recomienda dividirlas en subhistorias (“Renderizar tablero”, “Mostrar atriles”). |
| **Subissues coherentes y alineados** | Correcto | Las subtareas están correctamente creadas, aunque algunas repiten objetivos o no definen dependencias explícitas. |
| **Priorización y estimación visible** | Parcialmente correcto | Algunas historias incluyen prioridad, pero no todas muestran estimación o referencia temporal. |
| **Distribución por sprint** | Incorrecto | No se han etiquetado las historias por sprint, lo que impide evaluar la velocidad y productividad. |
| **Documentación complementaria (wiki o especificaciones)** | Parcialmente correcto | Existen referencias generales, pero faltan documentos específicos sobre reglas del juego y criterios de puntuación. |
| **Trazabilidad entre historias y código** | Incorrecto | Pocas historias están vinculadas a *commits* o *pull requests*. Se recomienda utilizar `Closes #ID` en los mensajes de confirmación. |
| **Validación y cierre formal de historias** | Parcialmente correcto | Las historias se cierran al finalizar el desarrollo, pero sin revisión formal ni evidencia de aceptación. |

### Hallazgos principales

1. **Variabilidad en la redacción:** algunas historias siguen el formato de usuario, otras son puramente técnicas.  
2. **Criterios de aceptación incompletos:** falta definición clara de las condiciones de éxito.  
3. **Tamaño desigual:** algunas historias son demasiado amplias y deberían dividirse.  
4. **Subissues redundantes:** repiten tareas sin reflejar dependencias.  
5. **Falta de planificación por sprint:** no permite evaluar productividad por iteración.  
6. **Documentación dispersa:** las reglas del juego y criterios de validación no están centralizados en la wiki.  
7. **Trazabilidad insuficiente:** no se relacionan las historias con sus *commits* ni pruebas asociadas.

### Conclusiones

Las historias de usuario del proyecto *Scrabble* presentan una **estructura sólida y coherente**, pero carecen de **uniformidad y trazabilidad completa**.  
Aunque el uso de GitHub es correcto, la gestión ágil puede mejorarse mediante una planificación más formal y medible.  

**Resultado de la revisión:** ✅ *Aceptado con modificaciones.*  

### Acciones correctivas recomendadas

1. **Dividir historias grandes** en subhistorias más específicas y manejables.  
2. **Definir criterios de aceptación medibles**. 
3. **Etiquetar historias con el sprint correspondiente** para medir velocidad y productividad.  
4. **Centralizar la documentación** del backlog, las reglas del juego y los criterios de calidad en la wiki.  
5. **Vincular *commits* y *pull requests*** con las historias mediante `Closes #ID`.  
6. **Cerrar historias solo tras verificación formal** de criterios de aceptación y revisión interna.

### Conclusión final

El backlog de historias de usuario del proyecto *Scrabble* demuestra una organización funcional y coherente,  
pero aún necesita **una estandarización completa** en la redacción, planificación y seguimiento  
para alcanzar la madurez esperada en proyectos gestionados con metodologías ágiles.  
