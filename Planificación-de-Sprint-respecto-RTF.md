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

Implementar la primera versión funcional de todos los juegos individuales de LogBait (BlackJack, Tragaperras/Slots, Ruleta, Carreras de Caballos y CoinFlip), incluyendo sus reglas, animaciones, sistemas de apuestas y conexión con el backend, y avanzar en las funcionalidades del usuario como estadísticas, perfil, historial de depósitos, gestión del saldo y pruebas unitarias.

---

## 2. Relación con la Estrategia y el Product Backlog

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

### Tareas épicas incluidas en el Sprint:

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

---

## 3. Estimaciones del Sprint (80 h disponibles)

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

---

## 4. Metodología de Trabajo

**El desarrollo de todos los juegos se realizará en paralelo**, distribuyendo al equipo por módulos:

### ✔ Módulo Juegos (paralelo)
Incluye:
- Blackjack  
- Ruleta  
- Slots  
- Carreras de Caballos  
- CoinFlip  

Cada juego se desarrolla de manera simultánea, manteniendo su propia lógica interna, flujo de apuestas, animaciones y conexión al backend.

### ✔ Módulo Usuario
En paralelo:
- Perfil del usuario  
- Acceso persistente al saldo  
- Historial de depósitos y pérdidas  
- Sistema de notificaciones  

### ✔ Módulo Datos y Estadísticas
En paralelo:
- Página de estadísticas  
- Relaciones de base de datos  

### ✔ Módulo Calidad
- Pruebas unitarias  
- Documentación  
- Revisión del Sprint I  

---

## 5. Riesgos e Impedimentos Previsibles

| Riesgo | Impacto | Prob. | Mitigación |
|--------|---------|--------|------------|
| Ruleta extremadamente compleja por cantidad de apuestas | Alto | Media | Implementar primero las apuestas esenciales |
| Animaciones pesadas pueden ralentizar el desarrollo | Medio | Media | Mantener primera versión simple |
| Integración de estadísticas con varias tablas | Medio | Media | Crear modelo mínimo funcional |
| Alto volumen de tareas simultáneas | Alto | Baja | División clara por módulos y reuniones frecuentes |

---

## 6. Definition of Done (DoD)

Una tarea está terminada cuando:

- Cumple los criterios de aceptación de su HU  
- Está integrada en main sin errores  
- Ha sido probada localmente  
- Está documentada en la Wiki o README  
- Cuenta con mínimo una prueba (unitaria o básica funcional)  
- Ha sido revisada por otro miembro del equipo  
- Validada en la reunión final del Sprint  

---

## 7. Ajustes derivados de la retrospectiva del Sprint I

- Documentación debe hacerse a la par del desarrollo.  
- Introducción de pruebas unitarias de forma temprana.  
- División clara por módulos dada la carga de trabajo.  
- Mayor priorización en funcionalidades esenciales por juego.  

