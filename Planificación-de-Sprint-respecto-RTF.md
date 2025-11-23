# Sprint Planning I

**Duración:** 2 semanas  
**Capacidad total del equipo:** **80 horas**

---

## 1. Sprint Goal

Establecer la estructura funcional inicial de LogBait, incluyendo la interfaz principal, el sistema de inicio de sesión, la definición del MVP y la base documental necesaria, para preparar el proyecto para la implementación de juegos y funcionalidades en sprints posteriores.

---

## 2. Relación con la Estrategia y el Product Backlog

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

---

## 3. Estimaciones del Sprint (80 h disponibles)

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

---

### 3.1 Tecnologías evaluadas (Flask y Node.js)

**Flask**  
Micro-framework ligero de Python ideal para aplicaciones web rápidas. Fácil de configurar, flexible y compatible con proveedores como *PythonAnywhere*. Es la base del backend durante las primeras versiones.

**Node.js**  
Entorno JavaScript orientado a alto rendimiento y conexiones concurrentes. Permite usar el mismo lenguaje en frontend y backend. Se considera para futuras versiones y despliegues en *Render*, donde la escalabilidad es más favorable.

---

## 4. Capacidad del equipo

- **Capacidad total:** 80 horas  
- Margen incluido para incidencias y ajustes.

---

## 5. Plan Tentativo de Trabajo (2 semanas)

### Semana 1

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

---

### Semana 2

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

---

## 6. Riesgos e Impedimentos Previsibles

| Riesgo | Impacto | Prob. | Mitigación |
|-------|---------|--------|------------|
| Elección inadecuada de tecnología | Medio | Media | Probar prototipos Flask y Node.js |
| Sobrecarga documental | Medio | Media | Repartir documentos entre miembros |
| Falta de experiencia común | Medio | Media | Revisiones de código y pautas claras |
| Cambios en requisitos iniciales del saldo | Bajo | Baja | Validar reglas con PO |

---

## 7. Definition of Done (DoD)

Una tarea se considera **terminada** cuando:

- Cumple los criterios de aceptación de la HU  
- Está integrada en la rama principal  
- Funciona correctamente en entorno local  
- No presenta errores críticos  
- Está documentada en README/Wiki  
- Ha sido revisada por otro miembro del equipo  
- El equipo valida su estado como *Done*

---

## 8. Ajustes derivados de retrospectivas previas

Este es el primer sprint, por lo que no se aplican ajustes.  
Los cambios derivados de retrospectivas se incorporarán a partir del Sprint II.

# Sprint Planning II

**Duración:** 2 semanas  
**Capacidad total del equipo:** **80 horas**

---

## 1. Sprint Goal

Implementar los primeros juegos individuales de LogBait (BlackJack, Tragaperras, Ruleta, Carreras de Caballos y CoinFlip), garantizar su funcionamiento completo para el usuario y comenzar la integración de estadísticas y pruebas unitarias del sistema.

---

## 2. Relación con la Estrategia y el Product Backlog

El Sprint II se centra en la entrega de **juegos funcionales individuales**, que representan el núcleo del valor de la plataforma. Todas estas historias han sido etiquetadas en el backlog como parte de Sprint II.

Historias de usuario relacionadas (según la tabla):

- **HU-12 – Pedir y plantarse en blackjack**  
- **HU-26 – Mostrar historial de depósitos y pérdidas**  
- **HU-37 – Jugadas predeterminadas en la ruleta**  
- **HU-46 – Modo sin animación en la ruleta**  
- **HU-47 – Ver los últimos números que han tocado en la ruleta**  
- **HU-48 – Introducir cantidad a apostar**  
- **HU-49 – Doblar y dividir en blackjack**  

Además, se completa el desarrollo de juegos inicialmente planificados:

- BlackJack (juego completo)  
- Tragaperras / Slots  
- Ruleta individual  
- Carreras de Caballos individual  
- CoinFlip  

Y se incluyen tareas documentales:

- Inicio del sistema de **estadísticas por usuario**  
- Página de **perfil del usuario**  
- **Pruebas unitarias**  
- Redacción de **FAQ, tutorial de uso, términos de aceptación y bibliografía**  
- Revisión del Sprint I  

---

## 3. Estimaciones del Sprint (80 h disponibles)

| Tarea | Relación con HU | Estimación |
|-------|-----------------|------------|
| Desarrollo completo de BlackJack | HU-12, HU-49 | 14 h |
| Implementación completa de Tragaperras (Slots) | — | 8 h |
| Desarrollo de Ruleta individual | HU-37, HU-46, HU-47, HU-48 | 14 h |
| Desarrollo de Carreras de Caballos (individual) | — | 10 h |
| Desarrollo de CoinFlip | — | 6 h |
| Inicio de la página de estadísticas del usuario | — | 6 h |
| Desarrollo página de perfil del usuario (datos + saldo) | HU-26 | 6 h |
| Redacción de documentación complementaria | — | 6 h |
| Implementación inicial de pruebas unitarias | — | 6 h |
| Revisión del Sprint I | — | 2 h |
| Margen para incidencias | — | 2 h |

**Total estimado: 80 horas**

---

## 4. Capacidad del equipo

- **Capacidad total:** 80 horas  
- Se reserva un margen razonable para incidencias y microajustes.

---

## 5. Plan Tentativo de Trabajo (2 semanas)

### Semana 1

**Día 1–2**
- Desarrollo de BlackJack completo  
- Inicio de Ruleta (tablero + zonas de apuesta)

**Día 3–4**
- Tragaperras (Slots)  
- Avance significativo en Ruleta (fichas, validaciones, historial)

**Día 5**
- Carreras de Caballos (lógica + animación)
- Revisión interna de progreso  

---

### Semana 2

**Día 6–7**
- Desarrollo de CoinFlip  
- Página de estadísticas (estructura + consultas BD)

**Día 8–9**
- Página de perfil (datos personales + recarga de saldo)  
- Pruebas unitarias iniciales  
- Documentación complementaria (FAQ, tutorial, términos, bibliografía)

**Día 10**
- Revisión final del Sprint II  
- Validación del Sprint Goal  
- Preparación del Sprint Planning III  

---

## 6. Riesgos e Impedimentos Previsibles

| Riesgo | Impacto | Prob. | Mitigación |
|--------|---------|--------|------------|
| Dificultad en la lógica de apuestas de Ruleta | Alto | Media | Desarrollar incrementalmente por tipos de apuestas |
| Complejidad de animaciones (caballos, ruleta, moneda) | Medio | Media | Simplificar animaciones en primera versión |
| Integración de estadísticas con BD puede retrasarse | Medio | Media | Establecer una estructura mínima y ampliarla en Sprint III |
| Falta de tiempo por gran volumen de juegos | Alto | Baja | Priorizar funcionalidades esenciales de cada juego |

---

## 7. Definition of Done (DoD)

Una tarea se considera finalizada cuando:

- Cumple todos los criterios de aceptación de su HU  
- Está integrada en la rama principal sin conflictos  
- Funciona correctamente en entorno local  
- No produce errores conocidos  
- Tiene documentación asociada actualizada  
- Ha sido revisada por otro miembro del equipo  
- El equipo confirma que está *Done* en la revisión del Sprint  

---

## 8. Ajustes derivados de la retrospectiva del Sprint I

En base a la retrospectiva previa:

- Se mejora la **planificación técnica** de juegos complejos.  
- Se decide **empezar antes la documentación** para evitar acumulación.  
- Se introduce un **margen de incidencias mejor definido** (2 h).  
- Se acuerda reforzar la **estructura de pruebas unitarias** desde este sprint.


