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
