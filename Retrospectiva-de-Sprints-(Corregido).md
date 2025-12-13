# Retrospectiva de Sprints

---

En este apartado, se incluyen las retrospectivas de cada uno de los Sprints, empleando en ellas el **método Estrella de mar**.

## Retrospectiva del Sprint 0

### Hechos observables y trabajo del equipo
Durante el Sprint 0, el equipo trabajó de manera conjunta en la definición de personajes y sus necesidades, sentando las bases del sistema de historias de usuario. Cada integrante creó una historia basada en un personaje asignado, incluyendo criterios de aceptación detallados. Posteriormente, el equipo se reunió para organizar estas historias en el sistema de issues de GitHub, donde quedaron ordenadas por tareas implementadas, en progreso o pendientes.

Este sprint permitió establecer los cimientos metodológicos, aunque se detectaron problemas como la falta de homogeneidad en la estructura de las historias y una extensión excesiva en algunas de ellas, dificultades que se corregirían más adelante.

#### ⭐ *Start Doing* — Empezar a hacer
- Estandarizar la estructura de las historias de usuario desde el inicio.  
- Realizar revisiones grupales breves para asegurar coherencia.  
- Utilizar plantillas comunes para HU y criterios de aceptación.

#### ⭐ *Keep Doing* — Mantener
- Excelente colaboración inicial en la definición de personajes.  
- Buena adaptación al trasladar las HU desde la wiki a issues.  
- Capacidad de reacción tras la presentación inicial.

#### ⭐ *More Of* — Hacer más
- Más validaciones previas antes de redactar documentación extensa.  
- Más reuniones de alineación cortas.  
- Mayor claridad en las necesidades de cada personaje.

#### ⭐ *Less Of* — Hacer menos
- Menos HU narrativas y excesivamente largas.  
- Evitar la dispersión documental.

#### ⭐ *Stop Doing* — Dejar de hacer
- Dejar de redactar HU sin criterios homogéneos.  
- Dejar de trabajar sin una plantilla acordada.

#### Acciones de mejora
1. Crear una plantilla estándar para HU.  
2. Centralizar toda la documentación inicial.  
3. Revisar criterios antes de redactar historias.

---

## Retrospectiva del Sprint I

### Hechos bbservables y trabajo del equipo
El Sprint I combinó avances técnicos y documentales relevantes. El reparto de trabajo fue muy claro:

- **Fernando:** Propuso nombres y logotipos, creando identidad visual.  
- **Jesús:** Elaboró el documento de gestión de riesgos, clasificando riesgos y evaluando su probabilidad/impacto.  
- **Clara:** Redactó políticas legales del proyecto (cookies, privacidad y copyright).  
- **Sergio:** Redactó la guía técnica para ejecutar la plataforma y desarrolló el MVP del proyecto.  
- **Román:** Programó el menú principal y las funcionalidades de registro e inicio de sesión. También preparó la configuración del servidor.  
- **Joan:** Mejoró la parte visual del menú principal, aportando claridad estructural.  
- **Pablo:** Redactó la documentación del sprint, incluyendo revisión y retrospectiva.

Se completaron el menú principal, el sistema de inicio de sesión/registro y documentación clave (MVP, gestión de riesgos, guías, identidad visual). Aunque el rendimiento fue positivo, algunas tareas estaban poco alineadas entre sí y faltó mayor homogeneidad en los criterios de aceptación.

#### ⭐ *Start Doing* — Empezar a hacer
- Añadir criterios de aceptación antes de cada implementación.  
- Introducir revisiones cruzadas entre desarrolladores.  
- Planificar prototipos visuales antes de implementar.

#### ⭐ *Keep Doing* — Mantener
- Comunicación fluida dentro del equipo.  
- Especialización por áreas de trabajo.  
- Reuniones efectivas para distribuir tareas.

#### ⭐ *More Of* — Hacer más
- Mayor estandarización visual y de interfaz.  
- Más validación temprana de ideas y prototipos.  
- Más unificación entre documentación técnica y desarrollo.

#### ⭐ *Less Of* — Hacer menos
- Menos documentación extensa antes de validarla.  
- Menos variabilidad en estilos visuales.

#### ⭐ *Stop Doing* — Dejar de hacer
- Dejar de implementar sin criterios claros.  
- Abandonar diseños visuales no unificados.

#### Acciones de mejora
1. Establecer criterios visuales compartidos.  
2. Revisión semanal de HU y su aceptación.  
3. Distribuir tareas de forma más equilibrada.

---

## Restrospectiva del Sprint II

### Hechos bbservables y trabajo del equipo
Este fue uno de los sprints con mayor carga técnica: se implementaron cinco juegos completos e interconectados, se añadieron pruebas unitarias y se reorganizó el backend. El reparto fue:

- **Fernando:** Pruebas unitarias de Ruleta y Coinflip.  
- **Jesús:** Reestructuración del backend modular, desarrollo completo de Coinflip y mejoras visuales.  
- **Clara:** Desarrollo de Carreras de Caballos y pruebas unitarias de Tragaperras. Ajustó probabilidades y mecánicas.  
- **Sergio:** Desarrollo completo de Ruleta Europea y ajuste visual del menú.  
- **Román:** Implementación de Tragaperras, conexión de juegos con base de datos, refactor de rutas, subida a servidor.  
- **Joan:** Desarrollo completo de Blackjack con lógica correcta del crupier y actualización en tiempo real.  
- **Pablo:** Pruebas unitarias de Blackjack y documentación técnica/legal del sprint.

Fue un sprint de enorme progreso, pero también aparecieron dificultades derivadas de trabajar en paralelo sin suficiente sincronización intermedia.

#### ⭐ *Start Doing* — Empezar a hacer
- Analizar dependencias entre juegos antes de desarrollarlos.  
- Integrar pruebas unitarias durante la implementación.  
- Realizar revisiones técnicas conjuntas entre desarrolladores.

#### ⭐ *Keep Doing* — Mantener
- Ritmo de desarrollo muy alto.  
- Modularización del backend correctamente aplicada.  
- Buen uso de pruebas unitarias para validar funcionalidad.

#### ⭐ *More Of* — Hacer más
- Más comunicación entre responsables de juegos.  
- Más documentación compartida para evitar errores.  
- Mayor alineación entre mecánicas que comparten lógica.

#### ⭐ *Less Of* — Hacer menos
- Menos implementaciones simultáneas sin revisión previa.  
- Menos dependencias backend-frontend sin validar antes.

#### ⭐ *Stop Doing* — Dejar de hacer
- Dejar errores críticos para el final del sprint.  
- Dejar de acumular deuda técnica.

#### Acciones de mejora
1. Integración continua entre módulos/juegos.  
2. Revisiones cruzadas obligatorias en cambios grandes.  
3. Alineación de lógicas comunes entre juegos.

---

## Retrospectiva del Sprint III

### Hechos observables y trabajo del equipo
Este sprint se centró en la creación del sistema multijugador, sincronización en tiempo real, chats, salas, panel de administrador y refactorización visual. El reparto fue:

- **Román:** Creación de salas, chat, Coinflip multijugador, rutas, sincronización en tiempo real y panel de administrador. Gestión del despliegue en PythonAnywhere.  
- **Jesús:** Rediseño visual del login/registro, reorganización del Dashboard, integración visual con salas, actualización de textos legales, reorganización de templates/endpoints y estilos uniformes.  
- **Clara:** Adaptación del juego Carreras de Caballos al sistema multijugador, dejando una base funcional sólida para el siguiente sprint.  
- **Sergio:** Desarrollo de Ruleta multijugador: sincronización de apuestas, animaciones, chat y resultados. Pruebas unitarias y RTF del grupo Scrabble.  
- **Joan:** Desarrollo de Blackjack multijugador: turnos sincronizados, comportamiento del crupier, integración del chat y pruebas de interfaz. RTF del proyecto Veneris.  
- **Pablo:** Realizó la RTF de la gestión de riesgos de Feudalia y pruebas unitarias.  
- **Fernando:** Elaboró la revisión y retrospectiva del sprint, añadiendo un análisis completo del rendimiento del equipo.

Finalmente, el equipo consiguió una versión multijugador funcional online. Sin embargo, el hosting gratuito provocó cargas lentas y comportamientos inconsistentes.

#### ⭐ *Start Doing* — Empezar a hacer
- Documentar detalladamente decisiones de arquitectura del multijugador.  
- Realizar pruebas de estrés antes del despliegue.  
- Analizar riesgos técnicos antes de iniciar funcionalidades críticas.

#### ⭐ *Keep Doing* — Mantener
- Excelente colaboración entre desarrolladores.  
- Buena modularidad del código y organización visual.  
- Gran capacidad de adaptación a problemas complejos.

#### ⭐ *More Of* — Hacer más
- Más pruebas sobre WebSockets, sincronización y latencia.  
- Más comunicación en equipo entre juegos multijugador.  
- Más planificación técnica previa.

#### ⭐ *Less Of* — Hacer menos
- Evitar subir grandes cambios directamente a producción.  
- Basarse menos en comportamiento local para prever producción.

#### ⭐ *Stop Doing* — Dejar de hacer
- Dejar de depender de hosting gratuito inestable.  
- Dejar de desplegar sin entorno de pruebas previa.

#### Acciones de mejora
1. Migrar el proyecto a Render para mayor estabilidad.  
2. Crear documento técnico del sistema multijugador.  
3. Mejorar mecanismos de reconexión y sincronización.  
4. Alinear procesos entre desarrolladores de juegos multijugador.

---

## Retrospectiva del Sprint IV

### Hechos observables y trabajo del equipo
En este sprint el equipo se centró en consolidar las funcionalidades multijugador, mejorar la arquitectura modular de los juegos, refinar el panel de administración, realizar pruebas unitarias y completar tareas de documentación, revisión técnica y migración del hosting.  
El reparto del trabajo fue el siguiente:

- **Jesús:**  
  Mejoras generales en el panel de administración, unificando las estadísticas de usuario entre el perfil y el panel admin. Amplió y refinó las opciones de gestión (cambiar datos, contraseña y eliminación del usuario) y las integró en la página de detalles. Mejoró el historial de depósitos junto con Román. Diseñó parte de la arquitectura modular de juegos: plantilla base, módulo de chat compartido e integración inicial en póker y otros juegos. Añadió la Quiniela a la página de inicio y actualizó los Términos de Uso y la Política de Privacidad.

- **Clara:**  
  Implementó Caballos Multijugador, arregló la actualización del saldo en la versión individual y mejoró la interfaz de la carrera, dejando una versión más pulida del juego.

- **Joan:**  
  Realizó pruebas unitarias de los módulos multijugador de Blackjack, Póker y Ruleta. Finalizó por completo el Blackjack Multijugador, haciendo que herede correctamente el estilo base, así como su versión individual. Corrigió la planificación, retrospectiva y revisión de los Sprints 1, 2 y 3, y la planificación del Sprint 4, incorporando las correcciones derivadas de la RTF de Feudalia.

- **Román:**  
  Implementó la Quiniela y colaboró en la planificación del sprint junto con Joan. Junto a Jesús, corrigió la estética de Carreras de Caballos. Desarrolló el sistema de mensajes motivacionales, redactó la FAQ y el Tutorial de uso, revisó documentos y realizó toda la migración del hosting a Render, mejorando así la estabilidad del proyecto.

- **Sergio:**  
  Implementó el Póker multijugador y mejoró ambas ruletas. Solucionó el bug que hacía que el número final de la ruleta no se     mostrara correctamente. Corrigió historias de usuario tras la revisión técnica formal del grupo Scrabble.

- **Pablo:**  
  Realizó la revisión del sprint y ayudó en la corrección de errores tras la revisión técnica formal (RTF) del grupo de   Veneris.

- **Fernando:**  
  Elaboró esta retrospectiva y participó también en la corrección de errores tras la revisión técnica formal (RTF) del grupo   de Veneris.

El equipo avanzó de manera sólida hacia una arquitectura más modular y un entorno más estable gracias a la migración a Render, además de mejorar significativamente la calidad mediante pruebas, revisiones y documentación.

#### ⭐ *Start Doing* — Empezar a hacer
- Extender la arquitectura modular a todos los juegos para facilitar mantenimiento y escalabilidad.  
- Incrementar la automatización de pruebas, especialmente para juegos complejos.  
- Crear un proceso estándar para la actualización de documentos del proyecto.  

#### ⭐ *Keep Doing* — Mantener
- La excelente colaboración y apoyo entre desarrolladores.  
- La modularidad creciente de la arquitectura.  
- El esfuerzo constante en revisiones técnicas y pruebas unitarias.  
- La mejora continua de la experiencia visual y funcional del panel admin y los juegos.  

#### ⭐ *More Of* — Hacer más
- Más pruebas sobre sincronización multijugador, reconexiones y manejo de estados.  
- Mayor uso de plantillas y módulos comunes para reducir duplicación de código.  
- Más comunicación entre responsables de cada juego para mantener coherencia funcional y visual.  

#### ⭐ *Less Of* — Hacer menos
- Evitar dependencias aisladas entre juegos que dificulten la modularidad.  
- Reducir intervenciones tardías en la estética o estructura que podrían planificarse desde el principio.  
- Menos correcciones urgentes en producción gracias a Render, aprovechando mejor entornos de prueba.  

#### ⭐ *Stop Doing* — Dejar de hacer
- Dejar de realizar cambios de arquitectura sin registrarlos adecuadamente.  
- Evitar dejar partes del sistema sin pruebas unitarias cuando afectan a la sincronización multijugador.  

#### Acciones de mejora
1. Completar la modularización de todos los juegos hacia la plantilla base y el módulo de chat común.  
2. Ampliar las pruebas unitarias y de carga, especialmente para juegos multijugador.  
3. Documentar los flujos principales del sistema tras la migración a Render.  
4. Crear una guía de buenas prácticas para el desarrollo de minijuegos multijugador.  
5. Refinar procesos de revisión técnica y mantenerlos en cada sprint.


## Retrospectiva del Sprint V (Sprint Final)

### Hechos observables y trabajo del equipo

El **Sprint V**, último del proyecto LogBait, estuvo orientado principalmente al **cierre definitivo del desarrollo**, la **mejora de la estabilidad**, la **reducción de deuda técnica** y la **preparación de la entrega final**, más que a la incorporación de nuevas funcionalidades.

Durante este sprint:

- Sergio se encargó de la **planificación del sprint**, realizó **ajustes finales en la Ruleta**, como la correcta importación del estilo general del proyecto y la sustitución del chat específico de la ruleta multijugador por el **chat común del sistema**, y redactó la **revisión y retrospectiva** de este último sprint.
- Joan participó en la **consolidación técnica final**, desarrollando **pruebas unitarias específicas para Carreras de Caballos multijugador**, aplicando la **plantilla base de juegos** tanto en Blackjack individual como multijugador y extendiendo dicha plantilla a varios juegos para **reducir duplicación de código y mejorar la mantenibilidad**.
- Román centró su trabajo en el **cierre de tareas pendientes y estabilización del proyecto**, intentando resolver problemas surgidos en Render con la Ruleta multijugador, corrigiendo la **duplicación de handlers** en Carreras de Caballos multijugador, implementando el **bloqueo de usuarios desde el chat**, mejorando las estadísticas mediante la diferenciación entre modos singleplayer y multiplayer, y actualizando finalmente el despliegue en Render.
- Jesús realizó numerosas **mejoras de interfaz y experiencia de usuario**, mejoró la **página de inicio**, integró el **FAQ en la web**, desarrolló **pruebas unitarias de Coinflip**, finalizó la aplicación de la plantilla base en Coinflip multijugador, colaboró en funcionalidades adicionales como un Easter egg, revisó completamente la wiki y completó historias de usuario relacionadas con **notificaciones del chat** y **limitadores de depósito configurables**.
- Clara, Fernando y Pablo se centraron en la **redacción de su parte de la memoria del proyecto** y en la **preparación de su parte de la presentación final**, contribuyendo al cierre documental y expositivo del trabajo. El resto de miembros también participaron en estas tareas.

Este sprint permitió cerrar el proyecto con un producto estable, documentado y preparado para su evaluación final.

---

### ⭐ Start Doing — Empezar a hacer

- Planificar explícitamente **sprints finales de cierre**, diferenciándolos de los sprints de desarrollo.
- Priorizar desde etapas tempranas la **unificación de componentes comunes** (plantillas, chat, handlers).
- Introducir antes métricas claras para diferenciar modos de juego en estadísticas.

---

### 🛑 Stop Doing — Dejar de hacer

- Intentar resolver en el último sprint problemas complejos dependientes del entorno de despliegue cuando no existe una solución estable garantizada.
- Mantener código duplicado entre versiones similares de juegos.
- Posponer pruebas unitarias críticas hasta las fases finales del proyecto.

---

### 🔄 Continue Doing — Seguir haciendo

- Uso de **plantillas base** para mejorar la mantenibilidad y escalabilidad.
- Trabajo colaborativo en la resolución de bugs y revisión de código.
- Revisión constante de la documentación (wiki y memoria).
- Coordinación del equipo para cerrar tareas pendientes antes de la entrega.

---

### ➕ More Of — Hacer más

- Automatización de pruebas para funcionalidades multijugador.
- Revisión temprana del comportamiento del proyecto en el entorno de despliegue final.
- Validaciones de usabilidad y accesibilidad con mayor antelación.

---

### ➖ Less Of — Hacer menos

- Cambios de última hora que afecten a componentes críticos.
- Dependencia excesiva del entorno local sin validación continua en producción.
- Introducción de nuevas funcionalidades en sprints de cierre.

---

### Conclusión del Sprint Final

El Sprint V ha servido para **cerrar definitivamente el proyecto LogBait**, consolidando funcionalidades, mejorando la calidad del código, completando la documentación y preparando la entrega final. El equipo ha priorizado la estabilidad y la calidad del producto frente a la ampliación de alcance, dando como resultado un sistema funcional, coherente y listo para su evaluación académica.
