# Revisión de Sprints

Este documento resume la revisión de los Sprints 0, I, II, III y IV del proyecto LogBait, relacionando el trabajo realizado con el Product Backlog, las historias de usuario completadas, las que quedan pendientes y los planes derivados para los siguientes sprints.

---

## Sprint 0 – Revisión

### 1. Resumen del incremento

Durante este sprint, las tareas desarrolladas estuvieron principalmente orientadas a la fase introductoria del proyecto:

- Se elaboraron las historias de usuario iniciales y se incorporaron en la wiki del repositorio.
- Tras la presentación, se identificó que las historias de usuario debían crearse de forma individual y ser más concisas.
- Como consecuencia, se trasladaron las historias desde la wiki al apartado de *issues* dentro de GitHub.

### 2. Relación con el Product Backlog

El Sprint 0 sirvió para transformar requisitos generales en **historias de usuario gestionables**, que constituyeron la base del Product Backlog. El cambio de la wiki a issues permitió:

- Relacionar cada historia de usuario con un identificador concreto.
- Asignar historias a miembros del equipo.
- Marcar su estado (pendiente, en progreso, completada).

### 3. Historias completadas / no completadas

- **Completado**: definición y creación de la mayoría de historias de usuario iniciales, con condiciones de aceptación asociadas y su incorporación a GitHub como issues.
- **No completado o pendiente de mejora**: se detectó que algunas historias eran demasiado extensas o mezclaban varios casos de uso, por lo que se planificó refinar su redacción en sprints posteriores.

### 4. Dificultades y decisiones

- Se aprendió la importancia de **dividir historias grandes** en historias más pequeñas y manejables.
- Se decidió utilizar GitHub como herramienta principal de gestión del Product Backlog.

### 5. Impacto en el siguiente sprint

- A partir del Sprint I, el trabajo técnico se pudo organizar alrededor de historias más claras y trazables.
- El equipo adoptó la gestión en issues como procedimiento estándar para nuevos requisitos.

---

## Sprint I – Revisión

### 1. Resumen del incremento

En este sprint se lograron avances significativos tanto en desarrollo como en gestión del proyecto.

#### Desarrollo del código

- Programación del **menú principal** y la **página de inicio de sesión**.
- El menú principal incluye cinco apartados para los distintos juegos, cada uno con imagen representativa y breve descripción.
- La página de inicio de sesión incorpora:
  - **Registro de nuevos usuarios** (correo, nombre de usuario y contraseña).
  - **Inicio de sesión** para usuarios ya registrados.

#### Gestión del proyecto en GitHub y documentación

- Definición del **nombre del proyecto** y diseño del **logotipo**, consolidando la identidad visual.
- Elaboración de una **lista de gestión de riesgos**, clasificados por naturaleza (administrativos, técnicos, de ventas, presupuestarios o de mercado) con probabilidad y gravedad.
- Redacción del **MVP (Producto Mínimo Viable)**, que marca lo imprescindible del sistema.
- Creación del apartado “**Guías**” en la wiki, con comandos necesarios en Python para generar el enlace que permite iniciar la casa de apuestas en entorno local.

### 2. Relación con el Product Backlog

Este sprint se centró en historias de usuario de alta prioridad, tales como:

- HU relacionadas con **menú principal**, **inicio de sesión/registro** y **acceso a la plataforma**.
- Historias referidas a **identidad de producto**, **riesgos**, **MVP** y **soporte técnico inicial**.

Estas historias proporcionan la base para que el usuario pueda acceder a LogBait y para que el equipo tenga una guía clara de riesgos y alcance.

### 3. Historias completadas / no completadas

- **Completadas**:
  - Historias relacionadas con el acceso de usuario (registro e inicio de sesión).
  - Historias sobre menú principal y navegación básica.
  - Creación del MVP y del documento de riesgos.
- **Pendientes**:
  - Historias específicas de juegos, que se posponen al Sprint II.
  - Ajustes posteriores en textos legales y diseños finales.

### 4. Dificultades y decisiones

- Coordinación entre documentación y desarrollo técnico.
- Decisión de centralizar documentación básica (guías de ejecución, riesgos, MVP) en la wiki para facilitar el acceso.

### 5. Expectativas para el siguiente sprint

- Comenzar el desarrollo de los **juegos principales** de la plataforma.
- Introducir **pruebas unitarias** para garantizar calidad desde etapas tempranas.

---

## Sprint II – Revisión

### 1. Resumen del incremento

#### Desarrollo del código

En este sprint se han implementado **cinco nuevos juegos** dentro de la plataforma:

1. **Blackjack**  
   - Versión completa: pedir carta, plantarse, doblar, dividir y tomar seguro.
   - Detección automática de blackjack.
   - Gestión de saldo en tiempo real.
   - Registro de estadísticas (victorias, derrotas, empates, blackjacks).
   - Sincronización con backend mediante API para registrar cada ronda.

2. **Carreras de Caballos**  
   - Simulador con cuatro caballos con atributos (velocidad, resistencia, multiplicador).
   - Apuestas previas a la carrera.
   - Lógica probabilística con factores aleatorios controlados.
   - Actualización de saldo en servidor y visualización de ganador y ganancias/pérdidas.

3. **Coinflip**  
   - Minijuego de Cara o Cruz con interfaz 3D animada.
   - Selección de lado y cantidad apostada (entrada manual o apuestas rápidas).
   - Validación de saldo y bloqueo de nuevas acciones durante la animación.
   - Historial de las cinco últimas jugadas.
   - Integración con backend vía API para saldo, resultado y estadísticas.

4. **Ruleta Europea**  
   - Ruleta interactiva con animaciones realistas, tablero completo y fichas arrastrables.
   - Apuestas internas y externas, con opciones especiales (duplicar, deshacer, repetir, etc.).
   - Cálculo automático de pagos según reglas oficiales.
   - Registro detallado de tiradas e integración con backend para estadísticas.

5. **Tragaperras (Slots)**  
   - Máquina de tres rodillos animados con efectos visuales.
   - Sistema de premios con tabla de pagos, hasta 50x.
   - Detección de combinaciones parciales.
   - Integración con backend para registrar apuestas, resultados y balance.

#### Gestión del proyecto en GitHub

- Inclusión de las **condiciones de aceptación** dentro de la página de Política de Privacidad.
- Incorporación de **pruebas unitarias** de todos los juegos implementados para validar mecánicas, reglas de apuestas y actualización de saldo.
- Gestión activa de versiones con ramas específicas y revisiones colaborativas.

### 2. Relación con el Product Backlog

En este sprint se han abordado las historias de usuario que definen el **núcleo funcional de LogBait como casa de apuestas**:

- HU relacionadas con cada juego (Blackjack, Ruleta, Slots, Carreras, Coinflip).
- HU ligadas a estadísticas por usuario, saldo y trazabilidad de resultados.
- HU centradas en pruebas y criterios de aceptación.

### 3. Historias completadas / no completadas

- **Completadas**:
  - Historias para cinco de los seis juegos previstos (todas menos Póker).
  - Historias asociadas a pruebas unitarias básicas.
  - Condiciones de aceptación integradas en la documentación legal.
- **Pendientes o parciales**:
  - **Póker**, que se pospone al Sprint IV.
  - Ajustes finos de Ruleta (colocación de fichas, saldo) indicados como pendientes.
  - Profundización en estadísticas avanzadas del usuario.

### 4. Dificultades y decisiones

- Complejidad de integrar múltiples juegos a la vez, manteniendo coherencia de saldo y estadísticas.
- Decisión consciente de posponer Póker al Sprint IV para no comprometer la calidad del resto.
- Aumento del uso de pruebas unitarias para reducir regresiones.

### 5. Impacto y expectativas

- La plataforma pasa a ser **jugable en modo individual** con casi todos los juegos.
- El siguiente foco será el **modo multijugador** y la experiencia compartida.

---

## Sprint III – Revisión

### 1. Resumen del incremento

En este sprint se ha realizado un progreso significativo en:

- El **sistema multijugador**.
- El desarrollo de **funcionalidades críticas** adicionales.
- La **mejora estructural y visual** de la plataforma.
- La **documentación técnica** y las pruebas unitarias.

#### Integración y creación del modo multijugador

- Adaptación de **Ruleta, Blackjack y Coinflip** a modalidad multijugador:
  - Sistema de **salas de espera**.
  - Sincronización de movimientos y acciones en tiempo real.
  - Inclusión de **chat** integrado.
  - Gestión coordinada de apuestas, resultados y estadísticas.
  - Actualización de estadísticas generales tanto en modo individual como multijugador.

#### Sistema de salas y backend

- Definición de rutas para creación, gestión y eliminación de salas.
- Estudio de librerías para eventos en tiempo real.
- Implementación de la lógica del servidor para distribuir mensajes y acciones entre los clientes.
- Preparación de la arquitectura para soportar múltiples salas en paralelo.

#### Carreras de Caballos multijugador

- Inicio de la adaptación del juego a modo multijugador, integrando la lógica de salas y primeros mecanismos de sincronización.
- Aunque no se ha finalizado, se ha dejado una base preparada para completarlo en el siguiente sprint (la versión actual no se ha subido aún a GitHub por provocar problemas).

#### Panel de administrador

- Desarrollo y consolidación de un **panel de control para superusuarios**:
  - Visualización de información relevante de usuarios y actividad.
  - Edición y eliminación de usuarios.
  - Integración del panel en la página de perfil de superusuario.
  - Actualización de diseño para unificarlo con el resto de la web.

#### Mejoras visuales y estructurales

- Rediseño de páginas de inicio de sesión y registro.
- Reestructuración del Dashboard e integración de salas multijugador.
- Inclusión del logo de la plataforma en la página principal.
- Nuevas páginas de Política de Privacidad y Términos de Uso, con enlaces visibles en el registro.
- Separación de elementos comunes en plantillas HTML para mayor modularidad.
- Reorganización de endpoints y plantillas para una mejor mantenibilidad.

#### Despliegue

- Actualización del proyecto en **PythonAnywhere** con los cambios del sprint.
- Resolución de problemas de dependencias y librerías derivados del uso de multijugador.

#### Gestión del proyecto en GitHub

- Reorganización del **Backlog** por sprints y responsables, con nuevas etiquetas.
- Reincorporación de pruebas unitarias de los juegos y funcionalidades principales, ahora en una carpeta específica `tests/`.
- Realización de varias **Revisiones Técnicas Formales (RTF)** de proyectos de otros grupos (Scrabble, Feudalia, Veneris).

### 2. Relación con el Product Backlog

En este sprint se han abordado las historias de usuario relacionadas con:

- **Modo multijugador** de varios juegos.
- **Salas, chat y sincronización en tiempo real**.
- **Panel de administrador** y herramientas de gestión.
- **Refactorización y modularidad** del código.
- **Despliegue en entorno real**.

### 3. Historias completadas / no completadas

- **Completadas**:
  - Multijugador de Ruleta, Blackjack y Coinflip.
  - Creación y gestión de salas con chat.
  - Panel de administrador.
  - Mejoras visuales y estructurales principales.
  - Subida del proyecto unificado a PythonAnywhere:  
    `https://logbait.pythonanywhere.com/`
- **Pendientes o parciales**:
  - Multijugador definitivo de Carreras de Caballos.
  - Implementación del juego de **Póker**.
  - Finalización de algunos textos legales y ajustes visuales menores.

### 4. Dificultades y decisiones

- Elevada complejidad técnica del multijugador en un entorno con hosting limitado.
- Decisión de posponer Carreras de Caballos multijugador completo y Póker al siguiente sprint para asegurar estabilidad.
- Necesidad de refactorizar código para mantener escalabilidad.

### 5. Expectativas y plan para el siguiente sprint

- Completar Carreras de Caballos multijugador.
- Desarrollar Póker (individual y multijugador).
- Optimizar rendimiento, especialmente de multijugador, en servidor externo (migración a Render).
- Consolidar diseño, corregir errores y revisar toda la documentación del proyecto.

---

## Sprint IV – Revisión

### 1. Resumen del incremento

Durante este sprint se han consolidado y ampliado funcionalidades clave del proyecto, centrándose en:

### **Multijugador y juegos**
- Implementación completa del **Póker multijugador**, totalmente integrado con salas, chat y sincronización en tiempo real.
- Mejora general de **Ruleta** (individual y multijugador), incluyendo la corrección del bug que impedía mostrar el número real generado en el giro.
- Adaptación final de **Carreras de Caballos multijugador**, con mejoras visuales, sincronización entre jugadores y actualización correcta del saldo.
- Ajustes de estilo y finalización del **Blackjack multijugador**, integrándolo con la plantilla base y unificando apariencia con el modo individual.
- Implementación de **Quiniela** como nuevo juego de apuestas deportivas.

#### **Arquitectura y estructura de la plataforma**
- Creación de una **plantilla HTML base para juegos**, aplicada ya a Tragaperras, Quiniela y Póker, y parcialmente extendida al resto.
- Implementación de un **módulo de chat reutilizable**, utilizado por todos los juegos multijugador.
- Separación de elementos comunes (estadísticas, chat, cabecera de sala, contenedor del juego…) en **plantillas parciales** para mayor modularidad y mantenibilidad.
- Mejoras en el **panel de administrador**, destacando:
  - Estadísticas unificadas entre perfil del usuario y panel admin.
  - Mejoras en edición de datos, cambio de contraseña y eliminación del usuario.
  - Historial de depósitos corregido y reorganizado.

### **Contenido, documentación y accesibilidad**
- Redacción completa del **FAQ** y del **Tutorial de Uso**.
- Implementación del sistema de **mensajes motivacionales** en los juegos.
- Corrección de historias de usuario a raíz de la **RTF del grupo Scrabble**.
- Corrección de planificación, retrospectivas y revisiones de los sprints 1, 2, 3 y 4 según la **RTF de Feudalia**.

#### **Pruebas y calidad**
- Pruebas unitarias realizadas para:
  - Póker multijugador  
  - Ruleta multijugador  
  - Blackjack multijugador  
- Verificación de estilos unificados y correcto funcionamiento entre modos individual y multijugador.

#### **Despliegue y rendimiento**
- **Migración completa del hosting** desde PythonAnywhere a **Render**, incluidas dependencias, configuración del servidor y pruebas de rendimiento.

### 2. Relación con el Product Backlog

En este sprint se han abordado historias de usuario relacionadas con:

- Multijugador avanzado (Póker, Ruleta, Caballos y Blackjack).
- Integración de Quiniela.
- Sistema modular para juegos y chat.
- Mejoras del panel de administrador y estadísticas.
- Documentación accesible (FAQ, Tutorial).
- Correcciones solicitadas en las RTF de Scrabble y Feudalia.
- Migración del entorno de despliegue.

### 3. Historias completadas / no completadas

#### **Completadas**
- Implementación del **Póker multijugador**.
- Mejoras y correcciones de **Ruleta**.
- Adaptación de **Carreras de Caballos multijugador**.
- Integración definitiva de **Blackjack multijugador** con la plantilla base.
- Implementación de **Quiniela**.
- Plantilla base modular para juegos + Módulo de chat.
- Mejoras del panel de administrador.
- Redacción del **FAQ** y del **Tutorial de Uso**.
- Correcciones de historias y documentación según RTF.
- Pruebas unitarias de Póker, Ruleta y Blackjack multijugador.
- Migración a Render.

#### **Pendientes o parciales**

- Actualizar Términos de Uso y Política de Privacidad  
- Estadísticas bien aplicadas por jugador en Ruleta  
- Suprimir estilos redundantes en Caballos  
- Diseño consistente global de LogBait  
- Coinflip sin animación (accesibilidad)  
- Elegir si quiero notificaciones  
- Cuotas adecuadas por dificultad  
- Promociones por correo  
- Ofertas ocasionales  
- Descubrimiento de salas por recomendación  
- Limitador de depósito configurable  
- Avisos de depósitos cercanos al límite  

### 4. Dificultades y decisiones

- Complejidad técnica al integrar Póker multijugador con salas, chat y sincronización.
- Necesidad de refactorizar estructura visual y modular para mantener escalabilidad.
- Problemas durante la migración a Render relacionados con dependencias y configuración del servidor.
- Ajustes y correcciones derivados de revisiones técnicas formales.

### 5. Expectativas y plan para el siguiente sprint

- Ajustes finales de **Carreras de Caballos multijugador** para su cierre definitivo.
- Unificación completa del diseño global de la plataforma.
- Mejora de accesibilidad (Coinflip sin animación, opciones de notificaciones).
- Corrección y ampliación de estadísticas en Ruleta.
- Continuar con historias relacionadas con límites de depósito, promociones y recomendaciones de salas.
- Cerrar las historias pendientes tras la migración a Render.
- Revisión completa de documentación técnica y funcional de cara a la entrega final.


## Sprint V – Revisión (Sprint Final)

### 1. Resumen del incremento

El **Sprint V**, último del proyecto, se centró principalmente en el **cierre definitivo de LogBait**, priorizando la **estabilidad**, la **mantenibilidad del código**, la **calidad del producto entregable** y la **finalización de la documentación**, más que en la incorporación de nuevas funcionalidades.

Aunque no se introdujeron grandes cambios estructurales, el trabajo realizado permitió:
- Corregir errores detectados tras el despliegue.
- Unificar plantillas y componentes comunes.
- Mejorar pruebas, estadísticas y accesibilidad.
- Completar historias de usuario pendientes relacionadas con control, seguridad y experiencia de usuario.
- Preparar el proyecto para su **entrega final y evaluación**.

---

### 2. Relación con el Product Backlog

Durante este sprint, el Product Backlog se orientó a:
- **Cerrar historias abiertas** de sprints anteriores.
- Refinar historias ya implementadas para cumplir completamente sus criterios de aceptación.
- Implementar funcionalidades de **control del usuario** (limitadores, notificaciones, bloqueo).
- Congelar el backlog, dejando explícitamente documentadas aquellas historias descartadas por alcance.

El backlog quedó así **consolidado y estabilizado**, sin previsión de nuevos desarrollos.

---

### 3. Historias completadas / no completadas

#### **Historias completadas**

- Correcciones y mejoras finales en **Ruleta**, incluyendo:
  - Importación correcta del estilo general del proyecto.
  - Sustitución del chat propio de la ruleta multijugador por el **módulo de chat común**.
- Aplicación de la **plantilla base de juegos** a:
  - Blackjack individual y multijugador.
  - Coinflip multijugador.
- Pruebas unitarias adicionales:
  - Coinflip.
  - Carreras de Caballos multijugador.
- Mejora de estadísticas:
  - Diferenciación clara entre partidas **singleplayer** y **multiplayer** en base de datos.
- Implementación del **bloqueo de usuarios desde el chat**, escalable a todas las salas.
- Funcionalidades de control del usuario:
  - Activación/desactivación de notificaciones del chat.
  - **Limitador de depósito configurable**.
  - Avisos al usuario sobre el importe restante permitido con el limitador activo.
- Mejoras de interfaz y usabilidad:
  - Página de inicio más informativa sobre qué es LogBait.
  - Mejora de la experiencia de las salas multijugador.
  - Integración del **FAQ** directamente en la web.
- Actualización final del despliegue en **Render** con los cambios aplicados.
- Finalización de la **memoria del proyecto** y preparación de la **presentación final**.

#### **Historias no implementadas (descartadas por alcance)**

- Promociones por correo y ofertas ocasionales.
- Recomendación automática de salas.
- Ajustes avanzados de cuotas por dificultad.
- Notificaciones externas adicionales.

Estas historias se documentan como **fuera de alcance del proyecto académico**, priorizando la estabilidad del sistema frente a nuevas funcionalidades.

---

### 4. Dificultades y decisiones

- Se detectaron **problemas inconsistentes entre entorno local y Render**, especialmente en la Ruleta multijugador, lo que obligó a priorizar la estabilidad general del sistema frente a una solución parcial.
- Se decidió **no seguir ampliando funcionalidades** y centrar el sprint en:
  - Eliminación de duplicación de código.
  - Unificación de handlers y plantillas.
  - Mejora de pruebas y experiencia de usuario.
- La decisión de **unificar versiones de juegos** permitió escalar fácilmente nuevas funcionalidades (bloqueo de usuarios, chat común) sin duplicar esfuerzo.
- Se priorizó la **calidad del entregable final** sobre la cantidad de historias implementadas.

---

### 5. Cierre del proyecto

Con la finalización del Sprint V:

- LogBait se presenta como un **producto funcional, estable y documentado**.
- El sistema cuenta con:
  - Juegos individuales y multijugador operativos.
  - Gestión de usuarios, estadísticas y control responsable del juego.
  - Interfaz coherente y modular.
  - Pruebas unitarias clave.
  - Documentación completa (Wiki, FAQ, Tutorial, memoria).
- El proyecto queda **listo para su evaluación académica**, sin backlog activo y con decisiones de alcance claramente justificadas.

Este sprint marca el **cierre definitivo del desarrollo** del proyecto LogBait.

