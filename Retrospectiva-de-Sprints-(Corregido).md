# Sprint Retrospective – Sprints 0, I, II y III (Método Estrella de Mar)

Esta retrospectiva analiza cómo ha funcionado el equipo de LogBait a nivel de personas, procesos, colaboración y herramientas a lo largo de los Sprints 0, I, II y III. Se utiliza la estructura de la **Estrella de Mar**: *Start doing, Keep doing, More of, Less of, Stop doing*.

---

## 1. Hechos observables por sprint (base de reflexión)

### Sprint 0

- El equipo (7 integrantes) se reunió para **diseñar los personajes** que protagonizan las historias de usuario.
- Se definieron las **características, necesidades y expectativas** de cada personaje, y se elaboraron las historias con sus condiciones de aceptación.
- Cada integrante tomó responsabilidad sobre un personaje y su historia.
- Finalmente, se migraron las condiciones de aceptación al sistema de **issues** para gestionar el estado de cada historia (implementada, en progreso o pendiente).

### Sprint I

- El sprint se centró sobre todo en **documentación**, aunque también se avanzó en código:
  - Creación del **menú principal**.
  - Implementación de **registro e inicio de sesión**.
- Se realizó una distribución explícita de tareas:

  - **Fernando**: apartado visual, búsqueda y propuesta de nombres y logotipos.  
  - **Jesús**: gestión de riesgos, identificando inconvenientes y valorando probabilidad y gravedad.  
  - **Clara**: marco legal (políticas de cookies, privacidad, copyright).  
  - **Sergio**: guía técnica de inicialización del sitio web y creación del MVP.  
  - **Román**: desarrollo técnico del menú principal y autenticación; configuración del servidor.  
  - **Joan**: mejoras visuales y estructurales del menú principal.  
  - **Pablo**: documentación general, informes de revisión y retrospectiva.

### Sprint II

- El equipo se centró en el **avance del desarrollo del programa**, implementando cinco de los seis juegos.
- Se trabajó también en **pruebas unitarias** y documentación técnica.

  - **Fernando**: pruebas unitarias de Ruleta y Coinflip.  
  - **Jesús**: reorganización de `app.py` en módulos, desarrollo completo de Coinflip, actualización de guías de wiki y mejoras de interfaz.  
  - **Clara**: implementación de Carreras de Caballos, pruebas unitarias de Carreras y Tragaperras, botón de ayuda y correcto manejo de probabilidades y saldo.  
  - **Sergio**: desarrollo de Ruleta Europea, integración con sistema de usuarios y estadísticas, rediseño de interfaz asociado.  
  - **Román**: página de Tragaperras, vinculación de todos los juegos con la base de datos, refactorización de rutas, corrección de errores y despliegue en servidor externo.  
  - **Joan**: desarrollo de Blackjack y verificación de todas sus funcionalidades.  
  - **Pablo**: pruebas unitarias de Blackjack y documentación general (condiciones de aceptación, informes de revisión y retrospectiva).

### Sprint III

- Fuerte foco en el **modo multijugador** y **mejora del sistema**:

  - **Román**: creación del núcleo técnico del multijugador y del sistema de salas, estudio de librerías de tiempo real, base del chat, implementación de Coinflip multijugador, panel de administrador y despliegue en PythonAnywhere.  
  - **Jesús**: rediseño visual de login y registro, reestructuración del Dashboard, integración del panel de administrador en perfil de superusuario, logo, textos legales, modularización de plantillas y reorganización de endpoints.  
  - **Clara**: inicio de Carreras de Caballos multijugador, adaptando la lógica a salas y sincronización.  
  - **Sergio**: desarrollo de Ruleta multijugador, sincronización de apuestas, chat, coordinación de animación y resultados; creación de tests unitarios; RTF de historias de Scrabble.  
  - **Joan**: implementación del Blackjack multijugador (sincronización de turnos, cartas, crupier, saldo y chat); RTF de Veneris (revisión, retrospectiva, planificación).  
  - **Pablo**: RTF de la gestión de riesgos de Feudalia y algunas pruebas unitarias adicionales.  
  - **Fernando**: revisión y retrospectiva del Sprint III, evaluando rendimiento, avances y puntos de mejora.

- Se consiguió desplegar por fin una versión unificada con multijugador en:  
  `https://logbait.pythonanywhere.com/`

---

## 2. Estrella de Mar

### 2.1 Start Doing (Empezar a hacer)

**Aspectos que deberíamos empezar a hacer a partir del siguiente sprint:**

- **Conectar explícitamente cada Sprint con el Product Backlog** en las reuniones finales:
  - Revisar historias completadas, no completadas y las causas.
  - Ajustar el backlog en función de lo aprendido.
- **Definir desde el inicio una capacidad de equipo realista (horas/sprint)** y comprobar a mitad de sprint si seguimos dentro de lo planificado.
- **Registrar de forma sistemática los impedimentos** (técnicos, de coordinación o de herramientas) en un lugar visible del equipo para analizarlos en la retrospectiva.
- **Acordar criterios de rendimiento para el multijugador** (tiempos máximos de carga, estabilidad mínima, etc.) y tomarlos como referencia.

### 2.2 Keep Doing (Seguir haciendo)

**Buenas prácticas que han funcionado y debemos mantener:**

- **Distribución clara de responsabilidades** por persona (como se hizo en Sprints I, II y III), con roles bien definidos para documentación, desarrollo, UI, pruebas, despliegue y gestión.
- **Uso de GitHub como herramienta central**:
  - Issues como historias de usuario.
  - Ramas específicas para cada nueva funcionalidad.
  - Wiki para guías y documentación técnica.
- **Desarrollo incremental y modular**:
  - Introducir primero versiones individuales de juegos.
  - Extender después a multijugador y funcionalidades avanzadas.
- **Elaboración de RTF y revisión cruzada con otros proyectos**, que ha reforzado la visión metodológica del equipo.
- **Pruebas unitarias** en los módulos principales para evitar regresiones (ya iniciadas en Sprints II y III).

### 2.3 More Of (Hacer más de)

**Aspectos positivos que ya hacemos y que conviene potenciar:**

- **Colaboración entre perfiles técnicos y de documentación**:  
  la documentación (MVP, riesgos, políticas, guías) ha acompañado razonablemente al desarrollo, pero podría estar aún más integrada en el día a día del sprint.
- **Refactorización y organización del código**:
  - La separación en módulos y plantillas comunes en Sprint III ha mejorado mucho la mantenibilidad.
  - Conviene seguir aplicando estos criterios en nuevas funcionalidades (Póker, Quiniela, migración a Render).
- **Transparencia sobre lo que queda pendiente**:
  - Se ha identificado claramente que Póker y Carreras multijugador se posponen a Sprint IV.
  - Es útil seguir señalando explícitamente qué se retrasa y por qué.

### 2.4 Less Of (Hacer menos de)

**Aspectos que han dificultado el avance y debemos reducir:**

- **Planificar sprints con demasiadas tareas grandes** sin descomponerlas adecuadamente (por ejemplo, Póker completo o Ruleta multijugador con todas sus variantes desde el principio).
- **Depender en exceso de un único miembro del equipo** para tareas críticas (p.ej. despliegue o lógica del multijugador). Esto genera cuellos de botella y aumenta el riesgo si esa persona no está disponible.
- **Dejar pruebas unitarias y ajustes de rendimiento para el final del sprint**, lo que ha provocado estrés y algunos errores en despliegue.

### 2.5 Stop Doing (Dejar de hacer)

**Prácticas que deberíamos evitar en futuros sprints:**

- **Usar la retrospectiva como un informe de progreso** (listado de tareas realizadas) en lugar de un análisis de procesos y dinámicas de equipo.
- **Posponer sistemáticamente tareas complejas sin revisar el enfoque**: si un juego o funcionalidad se retrasa varios sprints, conviene plantear un cambio de estrategia (dividir la historia, simplificar MVP, etc.) en lugar de simplemente desplazarla.
- **Hacer grandes cambios de arquitectura justo al final del sprint**, especialmente en el entorno de despliegue, ya que incrementa el riesgo de incidencias.

---

## 3. Reflexiones sobre personas, procesos y herramientas

### 3.1 Personas y colaboración

- La distribución de tareas por persona ha sido clara, y cada integrante ha asumido un rol concreto.  
- La colaboración ha sido buena, pero se ha observado cierta **centralización de responsabilidades críticas** (multijugador, despliegue) en pocas personas.
- Las revisiones cruzadas (RTF de otros proyectos) han demostrado capacidad para trabajar de forma rigurosa y crítica.

**Aprendizaje:**  
Es recomendable favorecer la **rotación parcial de responsabilidades técnicas** y que al menos dos personas conozcan cada módulo crítico (multijugador, despliegue, BD, etc.).

### 3.2 Procesos y metodología

- Se han utilizado Sprints con objetivos claros, aunque la conexión formal entre backlog, review y retrospectiva podía mejorar (ya corregido en este documento).
- Las pruebas unitarias han aparecido a partir de Sprint II, aportando valor inmediato.
- La gestión de riesgos se inició pronto (Sprint I) pero no siempre se ha revisado sistemáticamente en cada sprint.

**Aprendizaje:**  
Integrar de manera explícita la revisión de riesgos y la planificación de pruebas dentro de las ceremonias de Scrum mejora la previsibilidad del equipo.

### 3.3 Herramientas

- GitHub (issues, ramas, wiki) se ha consolidado como herramienta central de coordinación.
- PythonAnywhere ha permitido un despliegue accesible, pero ha mostrado **limitaciones de rendimiento** para el multijugador, motivando la futura migración a Render.
- Las librerías de tiempo real (para salas y chat) han sido un reto, pero han proporcionado una base sólida para el multijugador.

**Aprendizaje:**  
Las decisiones de infraestructura (como el hosting) deben revisarse a medida que el proyecto crece en complejidad, y no sólo cuando aparecen problemas de rendimiento.

---

## 4. Acciones de mejora concretas para próximos sprints

1. **Descomponer historias grandes** (Póker, Carreras multijugador, migración a Render) en subtareas pequeñas con criterios de aceptación claros.
2. **Definir una capacidad fija de 80h por sprint y no sobrepasarla**, dejando margen explícito para revisión y pruebas.
3. **Revisar en cada Sprint Review**:
   - Qué historias se completan.
   - Cuáles no y por qué.
   - Qué cambios se introducen en el backlog.
4. **Asignar un “co-responsable” técnico** para cada módulo crítico (multijugador, despliegue, BD, frontend principal) para reducir dependencia de una sola persona.
5. **Mantener y ampliar la batería de pruebas unitarias**, extendiéndola a:
   - Póker y Quiniela.
   - Multijugador de Carreras.
   - Migración a Render.
6. **Actualizar riesgos y documentación legal** en un momento concreto del sprint (por ejemplo, día 8–9) para que no se queden relegados al final.

---

## 5. Conclusión

A lo largo de los Sprints 0, I, II y III, el equipo de LogBait ha mostrado una clara evolución:

- De una fase inicial centrada en historias de usuario y documentación,  
- A una plataforma con casi todos los juegos individuales implementados,  
- Y finalmente a un sistema con multijugador funcional y despliegue en servidor externo.

La retrospectiva evidencia una **mejora progresiva en organización, modularidad y coordinación**, pero también señala la necesidad de:

- Planificar mejor la capacidad,  
- Descomponer funcionalidades complejas,  
- Compartir conocimiento entre miembros,  
- Y conectar de forma explícita backlog, review y retrospectives.

Las acciones propuestas servirán como guía para los siguientes sprints, especialmente para el cierre del proyecto con Póker, Quiniela, Carreras multijugador y migración definitiva a Render.
