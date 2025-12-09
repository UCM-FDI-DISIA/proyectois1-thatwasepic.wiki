# Planificación de Sprints

En este apartado se detalla la planificación que se ha realizado para cada uno de los Sprints.

---

## Sprint Planning I

**Duración:** 2 semanas  
**Capacidad total del equipo:** **80 horas**

### 1. Sprint Goal

Establecer la estructura funcional inicial de LogBait, incluyendo la interfaz principal, el sistema de inicio de sesión, la definición del MVP y la base documental necesaria, para preparar el proyecto para la implementación de juegos y funcionalidades en sprints posteriores.

### 2. Relación con la Estrategia y el Product Backlog

Este sprint se centra en las historias de usuario de **prioridad muy alta** asignadas a **Sprint I**, necesarias para que la plataforma sea mínimamente utilizable por un usuario registrado.

Historias de usuario relacionadas:

- **HU-8 – Menú Inicio (iniciar sesión y registrarse)**  
- **HU-6 – Menú principal**  
- **HU-25 – Crear interfaz para visualizar el saldo**  
- **HU-9 – Ingreso/retiro de dinero**  
- **HU-20 – Nuevos jugadores reciben créditos de apuesta**  

Además, se incluyen tareas técnicas y documentales que soportan la base del proyecto:

- Definición del **MVP**  
- Definición de la **Definition of Done (DoD)**  
- Documentación legal inicial  
- Gestión de riesgos  
- Evaluación de tecnologías (Flask, Node.js)

### 3. Estimaciones del Sprint (80 h disponibles)

| Tarea | Relación con HU | Estimación |
|-------|-----------------|------------|
| Implementar menú de inicio | HU-8 | 8 h |
| Implementar menú principal | HU-6 | 10 h |
| Crear interfaz para visualizar el saldo | HU-25 | 8 h |
| Implementar ingreso/retiro de dinero | HU-9 | 10 h |
| Créditos iniciales nuevos jugadores | HU-20 | 6 h |
| Gestión de riesgos | — | 4 h |
| Redacción del MVP | — | 3 h |
| Definition of Done (DoD) | — | 2 h |
| README.md inicial | — | 4 h |
| Evaluación tecnologías (Flask/Node.js) | — | 6 h |
| Documentación legal | — | 10 h |
| Creación Wiki | — | 5 h |
| Reuniones y cierre del sprint | — | 2 h |
| Margen incidencias | — | 2 h |

**Total estimado: 80 horas**

#### 3.1 Tecnologías evaluadas (Flask y Node.js)

**Flask**  
Micro-framework ligero de Python ideal para aplicaciones web rápidas. Fácil de configurar, flexible y compatible con proveedores como *PythonAnywhere*. Es la base del backend durante las primeras versiones.

**Node.js**  
Entorno JavaScript orientado a alto rendimiento y conexiones concurrentes. Permite usar el mismo lenguaje en frontend y backend. Se considera para futuras versiones y despliegues en *Render*, donde la escalabilidad es más favorable.

### 4. Capacidad del equipo

- **Capacidad total:** 80 horas  
- Margen incluido para incidencias y ajustes.

### 5. Plan Tentativo de Trabajo (2 semanas)

#### Semana 1

**Día 1–2**
- Menú de inicio (HU-8)  
- Menú principal (HU-6)

**Día 3–4**
- Vista de saldo (HU-25)  
- Ingreso/retiro (HU-9)  
- Evaluación tecnologías

**Día 5**
- Créditos iniciales (HU-20)  
- Gestión de riesgos  
- Reunión interna

#### Semana 2

**Día 6–7**
- Finalizar ingreso/retiro (HU-9)  
- Redacción MVP  
- Definición DoD

**Día 8–9**
- Documentación legal  
- README.md  
- Creación de la Wiki

**Día 10**
- Revisión final  
- Validación del Sprint Goal  
- Preparación del Sprint II

### 6. Riesgos e Impedimentos Previsibles

| Riesgo | Impacto | Prob. | Mitigación |
|-------|---------|--------|------------|
| Elección inadecuada de tecnología | Medio | Media | Probar prototipos Flask y Node.js |
| Sobrecarga documental | Medio | Media | Repartir documentos entre miembros |
| Falta de experiencia común | Medio | Media | Revisiones de código y pautas claras |
| Cambios en requisitos iniciales del saldo | Bajo | Baja | Validar reglas con PO |

### 7. Definition of Done (DoD)

Una tarea se considera **terminada** cuando:

- Cumple los criterios de aceptación de la HU  
- Está integrada en la rama principal  
- Funciona correctamente en entorno local  
- No presenta errores críticos  
- Está documentada en README/Wiki  
- Ha sido revisada por otro miembro del equipo  
- El equipo valida su estado como *Done*

### 8. Ajustes derivados de retrospectivas previas

Este es el primer sprint, por lo que no se aplican ajustes.  
Los cambios derivados de retrospectivas se incorporarán a partir del Sprint II.

---

## Sprint Planning II

**Duración:** 2 semanas  
**Capacidad total del equipo:** **80 horas**

### 1. Sprint Goal

Implementar la primera versión funcional de todos los juegos individuales de LogBait (BlackJack, Tragaperras/Slots, Ruleta, Carreras de Caballos y CoinFlip), incluyendo sus reglas, animaciones, sistemas de apuestas y conexión con el backend, y avanzar en las funcionalidades del usuario como estadísticas, perfil, historial de depósitos, gestión del saldo y pruebas unitarias.

### 2. Relación con la Estrategia y el Product Backlog

Este sprint representa el **primer gran incremento funcional** del proyecto: los usuarios podrán jugar a todos los juegos básicos en modo individual.

Además, se añaden funcionalidades críticas para la experiencia del usuario y la gestión interna del sistema.

### Historias de Usuario del Sprint II (todas según el backlog):

- **HU-10 – Pedir y plantarse en Blackjack (#12)**  
- **HU-30 – Doblar y dividir en Blackjack (#82)**  
- **HU-24 – Jugadas predeterminadas en la ruleta (#46)**  
- **HU-25 – Arrastrar fichas hasta el número correcto (#47)**  
- **HU-26 – Animación de la ruleta (#48)**  
- **HU-27 – Ver últimos números que han tocado (#49)**  
- **HU-28 – Modo sin animación en la ruleta (#50)**  
- **HU-29 – Introducir cantidad a apostar (#63)**  
- **HU-21 – Elegir si quiero notificaciones (#22)**  
- **HU-22 – Siempre tener acceso al saldo (#23)**  
- **HU-23 – Mostrar historial de depósitos y pérdidas (#26)**  
- **HU-16 – Tener un perfil de usuario y cambiar datos personales (#10)**  
- **HU-17 – Visualizar estadísticas de partidas apostadas/jugadas (#13)**  

#### Tareas épicas incluidas en el Sprint:

- **Desarrollo completo de Blackjack individual**  
- **Desarrollo completo de Ruleta individual**  
- **Desarrollo completo de Tragaperras (Slots)**  
- **Desarrollo completo de Carreras de Caballos individual**  
- **Desarrollo completo de CoinFlip**  
- **Implementación inicial de la página de estadísticas del usuario**  
- **Página de perfil del usuario (datos, saldo, historial)**  
- **Documento y estructura inicial de pruebas unitarias**  
- **Documentación complementaria (FAQ, tutorial, términos, bibliografía)**  
- **Revisión del Sprint I**

### 3. Estimaciones del Sprint (80 h disponibles)

| Tarea | Historias asociadas | Estimación |
|-------|----------------------|------------|
| Desarrollo completo de Blackjack | HU-10, HU-30 | 14 h |
| Desarrollo completo de Ruleta (todas sus funciones) | HU-24, HU-25, HU-26, HU-27, HU-28, HU-29 | 14 h |
| Desarrollo completo de Tragaperras (Slots) | — | 8 h |
| Desarrollo de Carreras de Caballos individual | — | 10 h |
| Desarrollo de CoinFlip | — | 6 h |
| Página de estadísticas del usuario | HU-17 | 6 h |
| Página de perfil (datos, saldo, historial) | HU-16, HU-22, HU-23 | 6 h |
| Sistema de notificaciones del usuario | HU-21 | 2 h |
| Implementación inicial de pruebas unitarias | — | 6 h |
| Documentación complementaria | — | 6 h |
| Revisión del Sprint I | — | 2 h |
| Margen de incidencias | — | 2 h |

**Total estimado: 80 horas**

### 4. Metodología de Trabajo

**El desarrollo de todos los juegos se realizará en paralelo**, distribuyendo al equipo por módulos:

#### ✔ Módulo Juegos (paralelo)
Incluye:
- Blackjack  
- Ruleta  
- Slots  
- Carreras de Caballos  
- CoinFlip  

Cada juego se desarrolla de manera simultánea, manteniendo su propia lógica interna, flujo de apuestas, animaciones y conexión al backend.

#### ✔ Módulo Usuario
En paralelo:
- Perfil del usuario  
- Acceso persistente al saldo  
- Historial de depósitos y pérdidas  
- Sistema de notificaciones  

#### ✔ Módulo Datos y Estadísticas
En paralelo:
- Página de estadísticas  
- Relaciones de base de datos  

#### ✔ Módulo Calidad
- Pruebas unitarias  
- Documentación  
- Revisión del Sprint I  

### 5. Riesgos e Impedimentos Previsibles

| Riesgo | Impacto | Prob. | Mitigación |
|--------|---------|--------|------------|
| Ruleta extremadamente compleja por cantidad de apuestas | Alto | Media | Implementar primero las apuestas esenciales |
| Animaciones pesadas pueden ralentizar el desarrollo | Medio | Media | Mantener primera versión simple |
| Integración de estadísticas con varias tablas | Medio | Media | Crear modelo mínimo funcional |
| Alto volumen de tareas simultáneas | Alto | Baja | División clara por módulos y reuniones frecuentes |

### 6. Definition of Done (DoD)

Una tarea está terminada cuando:

- Cumple los criterios de aceptación de su HU  
- Está integrada en main sin errores  
- Ha sido probada localmente  
- Está documentada en la Wiki o README  
- Cuenta con mínimo una prueba (unitaria o básica funcional)  
- Ha sido revisada por otro miembro del equipo  
- Validada en la reunión final del Sprint  

### 7. Ajustes derivados de la retrospectiva del Sprint I

- Documentación debe hacerse a la par del desarrollo.  
- Introducción de pruebas unitarias de forma temprana.  
- División clara por módulos dada la carga de trabajo.  
- Mayor priorización en funcionalidades esenciales por juego.

---

## Sprint Planning III

**Duración:** 2 semanas  
**Capacidad total del equipo:** **80 horas**

### 1. Sprint Goal

Implementar el sistema multijugador completo de LogBait, permitiendo que varios usuarios jueguen en tiempo real a Blackjack, Ruleta, Carreras de Caballos y CoinFlip dentro de salas compartidas, con chat integrado, sincronización total del estado del juego y visualización de resultados globales.  
Además, desarrollar la cuenta de administrador, optimizar la estructura del sistema y mejorar la interfaz, finalizando con la subida del proyecto a la web para pruebas reales.

### 2. Relación con la Estrategia y el Product Backlog

Este sprint introduce el **modo multijugador**, que representa uno de los pilares más importantes del proyecto. Todas las historias de usuario relacionadas deben implementarse de forma coordinada para permitir una experiencia real de juego online.

#### Historias de usuario del Sprint III (todas según el backlog)

##### 🔹 Multijugador por juego
- **HU-31 – Multijugador CoinFlip (#33)**  
- **HU-32 – Multijugador Blackjack (#36)**  
- **HU-33 – Multijugador Ruleta (#37)**  
- **HU-34 – Multijugador Carreras de Caballos (#38)**  

##### 🔹 Funciones sociales y visualización global
- **HU-35 – Ver el dinero de otros jugadores (#39)**  
- **HU-36 – Ver estadísticas de jugadores (#40)**  
- **HU-37 – Ver el resultado de todos los jugadores (#41)**  
- **HU-38 – Chat multijugador (#42)**  

##### 🔹 Salas y gestión de partidas
- **HU-39 – Crear salas (#43)**  
- **HU-40 – Unirse a salas (#44)**  
- **HU-41 – El creador inicia partida (#45)**  

##### 🔹 Administración del sistema
- **HU-42 – Crear rol de administrador (#51)**  
- **HU-43 – Panel de administración (#52)**  

##### 🔹 Optimización y rendimiento
- **HU-44 – Mejorar carga de interfaz (#53)**  
- **HU-45 – Optimización de gráficos y animaciones (#54)**  

##### 🔹 Despliegue y hosting
- **HU-46 – Subir el proyecto a la web (#55)**  
- **HU-47 – Probar multijugador en la web (#56)**  

##### 🔹 Pruebas
- **HU-48 – Tests unitarios multijugador (#57)**  

##### 🔹 Estadísticas avanzadas
- **HU-49 – Estadísticas multijugador en tiempo real (#58)**  

### 3. Estimaciones del Sprint (80 h disponibles)

| Tarea / Bloque | HU | Estimación |
|----------------|----|------------|
| Sistema de salas (crear, unirse, iniciar) | HU-39, HU-40, HU-41 | 10 h |
| Multijugador Blackjack | HU-32 | 10 h |
| Multijugador Ruleta | HU-33 | 10 h |
| Multijugador Carreras de Caballos | HU-34 | 10 h |
| Multijugador CoinFlip | HU-31 | 8 h |
| Chat multijugador + mensajes automáticos | HU-38 | 4 h |
| Ver dinero, estadísticas y resultados globales | HU-35, HU-36, HU-37 | 6 h |
| Estadísticas multijugador en tiempo real | HU-49 | 4 h |
| Rol administrador + panel administrativo | HU-42, HU-43 | 6 h |
| Optimización del código e interfaz | HU-44, HU-45 | 6 h |
| Subida del proyecto a la web + pruebas en hosting | HU-46, HU-47 | 4 h |
| Tests unitarios del multijugador | HU-48 | 4 h |
| Margen para incidencias | — | 2 h |

**Total estimado: 80 horas**

### 4. Metodología de Trabajo

Todo el desarrollo se realiza en **paralelo**, repartido en cuatro bloques:

#### ✔ Bloque 1 — Multijugador por juego  
Se desarrollan simultáneamente:
- Blackjack  
- Ruleta  
- Carreras de Caballos  
- CoinFlip  

Incluye: sincronización en tiempo real, estados compartidos, balance, apuestas, animaciones sincronizadas y transmisión de eventos.

#### ✔ Bloque 2 — Sistema de salas y comunicación  
Incluye:
- Crear salas  
- Unirse  
- Rol del creador  
- Inicio de partida  
- Chat en tiempo real  
- Mensajes automáticos del sistema  

#### ✔ Bloque 3 — Administración y optimización  
Incluye:
- Panel de administrador  
- Rol de administrador  
- Estadísticas en tiempo real  
- Optimización de interfaz  
- Optimización de animaciones y carga  

#### ✔ Bloque 4 — Despliegue y calidad  
Incluye:
- Subida a hosting  
- Pruebas de multijugador en la web real  
- Tests unitarios  
- Correcciones del sistema  

### 5. Riesgos e Impedimentos Previsibles

| Riesgo | Impacto | Prob. | Mitigación |
|--------|---------|--------|------------|
| El hosting gratuito puede ser demasiado lento para multijugador | Alto | Alta | Implementar optimizaciones agresivas y considerar Render |
| Sincronización en tiempo real difícil de depurar | Alto | Media | Registrar todos los eventos y usar logs WebSocket |
| Ruleta multijugador muy pesada | Alto | Media | Priorizar funciones esenciales |
| Posibles caídas en partidas simultáneas | Medio | Media | Añadir reconexión automática |
| Complejidad del panel admin | Medio | Baja | Entregar versión mínima funcional |

### 6. Definition of Done (DoD)

Una funcionalidad está *Done* cuando:

- Cumple los criterios de aceptación de su HU  
- Está integrada y sincronizada correctamente entre jugadores  
- Ha sido probada en sesión multijugador real  
- Ha sido testeada en el hosting  
- No tiene errores críticos  
- Está documentada en la Wiki  
- Ha sido revisada por el equipo  

### 7. Ajustes derivados de la retrospectiva del Sprint II

- Aumentar el esfuerzo en pruebas reales antes de entregar.  
- Dividir el trabajo en módulos mejor definidos.  
- Priorizar multijugador por impacto y dificultad.  
- Trabajar la optimización desde el principio del sprint.

---

## Sprint Planning IV

**Duración:** 2 semanas  
**Capacidad total del equipo:** **80 horas**

### 1. Sprint Goal

Corregir los errores detectados en el sprint anterior, completar las funcionalidades pendientes de los juegos multijugador, implementar Póker en ambos modos de juego, desarrollar Quiniela, optimizar el rendimiento del sistema en servidores externos y mejorar la documentación y coherencia general del proyecto, asegurando que la plataforma esté lista para su despliegue estable en Render.

### 2. Relación con la Estrategia y el Product Backlog

Este sprint consolida los dos pilares principales del proyecto:

1. **Finalizar el modo multijugador** (especialmente en juegos no completados).  
2. **Añadir nuevos juegos complejos** (Póker y Quiniela).  
3. **Optimizar rendimiento y despliegue externo**.

Además, se revisan los documentos fundamentales del proyecto para garantizar su calidad.

#### Historias de Usuario del Sprint IV (todas según el backlog)

##### 🔹 Funcionalidades clave de Póker
- **HU-4 – Póker sin límites de apuesta (#15)**  
- **HU-6 – Mover el dealer y las ciegas (#18)**  
- **HU-7 – Reglas de torneos profesionales (#24)**  
- **HU-12 – Ganador coherente a las cartas (#179)**  
- **HU-13 – Mostrar en todo momento el total del bote (#180)**  

##### 🔹 Mejoras y restricciones económicas
- **HU-1 – Aviso cuando se hayan depositado demasiado (#2)**  
- **HU-2 – Limitador de depósito configurable (#3)**  
- **HU-8 – Cuotas adecuadas a su dificultad (#21)**  
- **HU-5 – Promociones por correo (#16)**  
- **HU-3 – Ofertas ocasionales (#14)**  

##### 🔹 Multijugador pendiente / correcciones
- **HU-15 – Turno del crupier (#130)**  
- **HU-16 – Final de la partida (#131)**  

##### 🔹 Nuevos juegos
- **HU-14 – Implementación de Quiniela (#206)**  

##### 🔹 Estilo, UX y rendimiento
- **HU-10 – Animación de la ruleta (revisión final) (#48)**  
- **HU-11 – Mejora de botones (#156)**  

##### 🔹 Automatismos y calidad
- **HU-17 – Plantado automático al finalizar turno (#175)**  

### 3. Estimaciones del Sprint (80 h disponibles)

| Tarea / Bloque | HU | Estimación |
|----------------|----|------------|
| Implementación completa de Póker (ambos modos) | #15, #18, #24, #179, #180 | 18 h |
| Implementación multijugador de Carreras de Caballos | — | 10 h |
| Desarrollo de Quiniela | #206 | 10 h |
| Correcciones multijugador (turno crupier, fin partida, sincronización) | #130, #131 | 6 h |
| Corrección de errores del sprint anterior | — | 6 h |
| Pruebas unitarias faltantes y revisiones al cambiar código | #175 | 6 h |
| Revisión y corrección de Historias de Usuario | — | 4 h |
| Implementación de mensajes motivacionales | — | 4 h |
| Consolidación del diseño general del proyecto | #156 | 4 h |
| Migración a Render + BD externa + adaptación de funcionalidades | — | 8 h |
| Revisión de documentos del proyecto | — | 2 h |
| Margen para incidencias | — | 2 h |

**Total estimado: 80 horas**

### 4. Metodología de Trabajo

El equipo trabajará en **paralelo**, distribuyendo el esfuerzo en cinco grandes módulos:

#### ✔ Módulo 1 — Nuevos juegos
Incluye:
- Póker completo (ambos modos)  
- Quiniela  
- Ajustes de reglas avanzadas  

#### ✔ Módulo 2 — Multijugador pendiente
Incluye:
- Carreras multijugador  
- Turnos del crupier  
- Finalización correcta de partidas  
- Sincronización de estados y balances  

#### ✔ Módulo 3 — Optimización y migración
Incluye:
- Migración a Render (hosting moderno)  
- Adaptación de base de datos  
- Mejora de rendimiento en partidas reales  
- Ajuste de latencia  

#### ✔ Módulo 4 — Calidad y coherencia
Incluye:
- Revisión de historias de usuario  
- Pruebas unitarias completas  
- Corrección de errores  
- Mensajes motivacionales  
- Mejora de botones y diseño  

#### ✔ Módulo 5 — Documentación
Incluye:
- Revisión de documentos legales  
- Revisión de gestión de riesgos  
- Adecuación de planificación, retrospectiva y review  

### 5. Riesgos e Impedimentos Previsibles

| Riesgo | Impacto | Prob. | Mitigación |
|--------|---------|--------|------------|
| Póker es extremadamente complejo de implementar | Alto | Medio | Priorizar funcionamiento básico antes de reglas avanzadas |
| Migración a Render puede romper funcionalidades | Alto | Alto | Pruebas continuas al migrar cada módulo |
| Latencia en multijugador en servidor externo | Alto | Alto | Optimizar comunicación WebSocket y payloads |
| Quiniela requiere modelado nuevo en BD | Medio | Medio | Prototipo inicial antes de integración general |
| Alta carga de correcciones del sprint anterior | Medio | Medio | Reparto paralelo de incidencias |

### 6. Definition of Done (DoD)

Una funcionalidad está terminada cuando:

- Cumple criterios de aceptación definidos  
- Está migrada correctamente a Render  
- Funciona en entorno local **y externo**  
- Ha pasado pruebas unitarias asociadas  
- Ha sido sincronizada con BD externa  
- La documentación correspondiente está actualizada  
- Se revisó el código por otro miembro del equipo  

### 7. Ajustes derivados de la retrospectiva del Sprint III

- Priorizar rendimiento sobre estética.  
- Evitar saturar el hosting gratuito (migración necesaria).  
- Definir con claridad qué funcionalidades quedan pendientes por cada juego.  
- Documentar inmediatamente después de implementar para evitar olvidos.  

---

## Sprint Planning V

**Duración:** 2 semanas  
**Capacidad total del equipo:** 40 horas  

---

### 1. Sprint Goal

Unificar las plantillas base de todos los juegos, resolver errores estructurales de individual/multijugador, mejorar la interfaz y la comunicación interna, reforzar la estabilidad mediante pruebas unitarias y preparar la documentación final del sistema.

### 2. Historias de Usuario incluidas (según el backlog)

#### 🔹 Unificación y Plantillas Base
- **#217 — Unificar distintos modos de juego en Ruleta**
- **#212 — Unificar versiones de un jugador y multijugador en los juegos**
- **#213 — Usar plantilla base especial en los juegos (tarea central del sprint)**
- **#219 — Usar plantilla base de juegos en Blackjack (individual)**
- **#247 — Usar plantilla base de juegos en Blackjack (multijugador)**
- **#224 — Usar plantilla base de juegos en Ruleta (individual)**
- **#248 — Usar plantilla base de juegos en Ruleta (multijugador)**
- **#246 — Usar plantilla base de juegos en Carrera de Caballos (multijugador)**

#### 🔹 Correcciones y mejoras
- **#249 — Mejorar interfaz y usabilidad de las páginas de salas multijugador**
- **#202 — Mostrar aviso cuando se hayan depositado cantidades cercanas al límite**
- **#251 — Mostrar notificaciones si el chat está oculto**
- **#243 — Revisar toda la Wiki (documentación general)**

#### 🔹 Pruebas Unitarias
- **#197 — Implementar pruebas unitarias de los juegos multijugador**
- **#200 — Pruebas unitarias carrera de caballos**
- **#201 — Pruebas unitarias CoinFlip**

#### 🔹 Otros
- **#214 — Unificar distintos modos de juego en CoinFlip**
- **#252 — Easter Egg (baja prioridad, pero incluido en la imagen)**

### 3. Sprint Breakdown (tareas → HUs → horas)

#### ✔ Bloque 1 — Unificación y Plantillas Base (20 h)

| Tarea | HU asociada | Estimación |
|-------|-------------|------------|
| Aplicar plantilla base especial a TODOS los juegos | #213 | 4 h |
| Unificar individual/multijugador en todos los juegos | #212 | 4 h |
| Integrar plantilla base en Blackjack (individual) | #219 | 2 h |
| Integrar plantilla base en Blackjack (multijugador) | #247 | 2 h |
| Integrar plantilla base en Ruleta (individual) | #224 | 2 h |
| Integrar plantilla base en Ruleta (multijugador) | #248 | 2 h |
| Integrar plantilla base en Carreras de Caballos | #246 | 2 h |
| Unificar modos de juego en Ruleta | #217 | 1 h |
| Unificar modos de juego en CoinFlip | #214 | 1 h |

#### ✔ Bloque 2 — Corrección de interfaz y usabilidad (10 h)

| Tarea | HU asociada | Estimación |
|-------|-------------|------------|
| Mejorar interfaz y usabilidad de salas multijugador | #249 | 6 h |
| Mostrar notificaciones si el chat está oculto | #251 | 2 h |
| Mostrar aviso cuando se haya depositado demasiado | #202 | 2 h |

#### ✔ Bloque 3 — Pruebas Unitarias (2 h)

| Tarea | HU asociada | Estimación |
|-------|-------------|------------|
| Pruebas unitarias multijugador globales | #197 | 0,5 h |
| Pruebas unitarias Carrera de Caballos | #200 | 0,5 h |
| Pruebas unitarias CoinFlip | #201 | 0,5 h |
| Ajustes de pruebas de integración tras aplicar plantillas | #213 | 0,5 h |

#### ✔ Bloque 4 — Documentación y elementos menores (4 h)

| Tarea | HU asociada | Estimación |
|-------|-------------|------------|
| Revisar y actualizar toda la Wiki | #243 | 2 h |
| Easter Egg (baja prioridad) | #252 | 2 h |

#### ✔ Bloque 5 — Margen de incidencias (4 h)

| Tarea | HU asociada | Estimación |
|-------|-------------|------------|
| Hotfixes, integración, refactor adicional derivado de plantillas | (afecta a todas) | 4 h |

### 4. Definition of Done (DoD)

Una tarea se considera finalizada cuando:

- Utiliza la **plantilla base unificada (#213)**.  
- Funciona en **modo individual** y **modo multijugador** (#212).  
- Ha pasado las **pruebas unitarias asociadas** (#197–#201–#200).  
- La interfaz cumple con los requisitos de usabilidad (#249).  
- La documentación está actualizada (#243).  
- No rompe ningún flujo existente.  
- Otro miembro del equipo ha revisado la integración.  

### 5. Riesgos del Sprint

| Riesgo | Impacto | Prob. | Mitigación |
|--------|---------|--------|------------|
| Refactor grande por plantilla base rompe juegos | Alto | Alto | Integrar por fases, activar tests progresivamente |
| Incompatibilidad individual/multijugador | Alto | Medio | Unificación (#212) con pruebas tempranas |
| Mucho trabajo de pruebas | Medio | Alto | Priorización por uso real: Ruleta → Blackjack → CoinFlip → Carreras |
| Dependencias entre juegos | Medio | Medio | Mantener arquitectura modular del #213 |
