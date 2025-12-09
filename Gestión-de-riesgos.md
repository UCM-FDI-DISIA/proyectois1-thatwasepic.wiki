# Gestión de riesgos

En este apartado se tratan los distintos riesgos que pueden surgir durante el desarrollo del proyecto, abordando estrategias de prevención, mitigación y contingencia, así como mecanismos de supervisión y revisión periódica de los mismos.

Se priorizan los riesgos más críticos y probables siguiendo la **regla de Pareto**, de manera que los esfuerzos se centran en los riesgos que realmente pueden comprometer el proyecto. Los riesgos de menor prioridad se monitorizan de forma continua.

---

## Clasificación de riesgos

Los riesgos se clasifican según su **tipo**, su **gravedad** y la **probabilidad de ocurrencia**. Se asigna prioridad a cada riesgo con el fin de planificar su gestión de forma eficiente.

### Tipos de riesgos

- **Riesgos técnicos:** relacionados con el código, integración con APIs externas o plataformas de terceros.  
- **Riesgos de mercado:** relacionados con la competencia y cambios en el sector.  
- **Riesgos de ventas:** pérdida de visibilidad o adopción del producto.  
- **Riesgos administrativos:** gestión y organización del equipo de trabajo.  
- **Riesgos presupuestarios:** limitaciones económicas o de infraestructura.

---

### Orden de prioridad

Se calcula la prioridad \(P\) de cada riesgo según la gravedad \(g\) y la probabilidad \(p\):

$$
P = \frac{g + p}{2}
$$

y se traduce en categorías:

$$
\text{Prioridad} =
\begin{cases}
\text{Muy alta} & \text{si } P \geq 0.75 \\
\text{Alta} & \text{si } 0.5 \leq P < 0.75 \\
\text{Media} & \text{si } 0.25 \leq P < 0.5 \\
\text{Baja} & \text{si } P < 0.25
\end{cases}
$$

- **Probabilidad \(p\):** real entre 0 y 1 (representable como porcentaje).  
- **Gravedad \(g\):** discretos: 1 (Crítico), 0.75 (Grave), 0.5 (Considerable), 0.25 (Leve).

#### Interpretación de la gravedad

1. **Crítico (g = 1):** riesgo que puede matar el proyecto; planes listos para aplicar inmediatamente y con plan B.  
2. **Grave (g = 0.75):** puede dañar la reputación y provocar pérdida significativa de usuarios (~40 %).  
3. **Considerable (g = 0.5):** puede causar pérdida notable de usuarios (~10 %).  
4. **Leve (g = 0.25):** impacto limitado y recuperación sencilla.

---

## Riesgos priorizados

> [!Warning]
> Solo se detallan los riesgos más críticos y graves según la regla de Pareto. Los demás se monitorizan periódicamente y se documentan en la Wiki.

| Prioridad | Gravedad | Tipo | Riesgo | Descripción | Probabilidad |
|--|--:|:---:|:---|:---|--:|
| Muy alta | Crítico | Técnico | **Vulnerabilidades de seguridad** | El producto maneja datos sensibles (p. ej., bancarios). Una filtración puede ser fatal. | 20 % |
| Muy alta | Crítico | De ventas | **Incumplimiento de normativas legales** | Necesario cumplir legislación de apuestas y protección de datos (RGPD, licencias). | 40 % |
| Muy alta | Crítico | Técnico | **Ataques externos** | Baja protección frente a DDoS o hackeos puede interrumpir servicios críticos. | 25 % |
| Alta | Grave | Administrativo | **Escasez de tiempo para el desarrollo** | Limitación de tiempo debido a cargas académicas y otras obligaciones. | 90 % |
| Alta | Grave | Administrativo | **Mala planificación y gestión del desarrollo** | Falta de consenso o decisiones inadecuadas retrasan avances. | 80 % |
| Alta | Grave | Técnico | **Pérdida o corrupción de datos** | Cambios inadecuados en bases de datos pueden eliminar o modificar información. | 50 % |
| Alta | Presupuestario | Presupuestario | **Falta de infraestructuras o recursos económicos** | Limitaciones económicas pueden impedir contratar servicios necesarios. | 60 % |

> Los demás riesgos se registran en la **Wiki** y se supervisan periódicamente.

---

## Plan de supervisión de riesgos

- Cada riesgo tiene un responsable asignado.  
- Se revisan al final de cada sprint y tras eventos importantes.  
- Se actualizan gravedad y probabilidad según la experiencia adquirida en sprints anteriores.  
- Todos los cambios se documentan en la Wiki del proyecto.

---

## Planes de gestión de riesgos

Cada riesgo incluye:

- **Estrategias de prevención:** antes de que ocurra el riesgo, para evitar su aparición.  
- **Plan de mitigación:** aplicado durante el riesgo para reducir impacto.  
- **Plan de contingencia:** aplicado tras la ocurrencia del riesgo para minimizar pérdidas.

| Riesgo | Estrategias de prevención | Plan de mitigación | Plan de contingencia |
|--|--|--|--|
| **Vulnerabilidades de seguridad** | Encriptación, HTTPS, buenas prácticas de programación | Revisiones de código frecuentes | Restaurar copias de seguridad, aplicar parches |
| **Incumplimiento de normativas legales** | Revisar legislación, políticas de privacidad | Consultar expertos legales | Desactivar funciones no conformes temporalmente |
| **Ataques externos** | Firewalls, autenticación robusta | Monitorear conexiones | Bloquear IPs sospechosas, restaurar servicios |
| **Escasez de tiempo para el desarrollo** | Planificación realista y control semanal | Ajuste del alcance y redistribución de tareas | Apoyo entre miembros y priorización de tareas |
| **Mala planificación y gestión del desarrollo** | Reuniones semanales, Kanban, historias claras | Ajuste de prioridades | Extender plazos internos o reducir alcance |
| **Pérdida o corrupción de datos** | Copias de seguridad automáticas | Revisar cambios en bases de datos | Restaurar última copia válida |
| **Falta de infraestructuras o recursos económicos** | Uso de servicios gratuitos, planificación de gastos | Priorización de recursos esenciales | Reducir funcionalidades no críticas |

---

## Observaciones finales

- La gestión de riesgos ahora prioriza los más críticos y graves.  
- Se incorpora un plan de supervisión, revisiones periódicas y actualización de gravedad/probabilidad.  
- Toda la información está documentada en la Wiki para cumplir con la revisión técnica formal.
