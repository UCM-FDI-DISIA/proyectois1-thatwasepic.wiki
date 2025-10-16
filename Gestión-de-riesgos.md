# Gestión de riesgos

En este apartado trataremos los distintos riesgos que pueden surgir a lo largo del desarrollo del proyecto, y abordaremos las posibles soluciones frente a ellos o mecanismos de minimización de los daños de los mismos.

## Clasificación de riesgos

Los posibles riesgos que conlleva este proyecto se clasifican según su naturaleza o tipo y la gravedad de los mismos. También se predice la probabilidad de que estos ocurran, para después asignarles una prioridad en base a este criterio y a su gravedad. Estos tipos y gravedades son los que se detallan a continuación.

### Tipos de riesgos

-   **Riesgos técnicos:** aquellos cuya causa y posible solución involucra principalmente al código del software propio o externo que usa el proyecto y su integración con otras plataformas o servicios.
-   **Riesgos de mercado:** aquellos que surgen de la competitividad con otros productos del sector que tengan características similares.
-   **Riesgos de ventas:** aquellos que conlleven pérdida de visibilidad y/o adopción del producto por parte de los usuarios.
-   **Riesgos administrativos:** aquellos relativos a la gestión y organización que realiza el grupo de trabajo sobre el proyecto (tanto en el desarrollo de software como tal, como en la planificación y documentación).
-   **Riesgos presupuestarios:** aquellos que son producto de las limitaciones que los recursos disponibles pueden provocar en el proyecto, en términos de productividad en el desarrollo y posibilidades de implementar nuevas funcionalidades.

### Orden de gravedad

1.  **Crítico ($1$):** riesgos de gravedad máxima que, en caso de no gestionarse debidamente, implicarían la muerte del producto en el mercado. Sus planes de mitigación deben estar *perfectamente elaborados* (y, a ser posible, constar de una solución alternativa o plan B en caso de que la solución deseable no sea aplicable) y listos para aplicarse de inmediato.
2.  **Grave ($0.75$):** riesgos que podrían dañar seriamente la reputación del producto y provocar una pérdida significativa de usuarios (~40 %), pero que no implican su muerte inmediata.
3.  **Considerable ($0.5$):** riesgos que pueden conllevar una pérdida notable de usuarios (~10 %), aunque no necesariamente por daños en la reputación, sino por no adaptarse a las necesidades de los usuarios.
4.  **Leve ($0.25$):** riesgos cuyo impacto es perceptible, pero de los cuales la recuperación es relativamente sencilla.

### Orden de prioridad

En base al orden de gravedad ($g \in [0,1]$) y a la probabilidad ($p \in [0,1]$) que tiene cada riesgo, se calcula su prioridad ($P$) de acuerdo con la siguiente ecuación:

$$
    P := g \cdot p
$$

para así asignarles una representación textual más simplificada en base a este criterio:

$$
    \text{Prioridad} := \begin{cases}
        \text{Muy alta} & \text{si } P \geq 0.75 \\
        \text{Alta} & \text{si } 0.5 \leq P < 0.75 \\
        \text{Media} & \text{si } 0.25 \leq P < 0.5 \\
        \text{Baja} & \text{si } P < 0.25
    \end{cases}
$$

## Riesgos potenciales identificados

| Gravedad | Tipo | Riesgo | Descripción | Probabilidad |
|--:|:---:|:-------:|:-----------------------|--:|
| Alta | Administrativo | Retrasos por falta de experiencia en las tecnologías usadas | El proyecto se desarrolla en una modalidad (programación web) y lenguaje de programación (Java, HTML, JavaScript), y emplea conocimientos (redes, bases de datos, etc.) sobre los que se tiene escasa o nula experiencia de trabajo. Esto podría afectar a la productividad en el desarrollo del mismo. | 70 % |
| Muy alta | Técnico | Vulnerabilidades de seguridad | El producto maneja información personal especialmente sensible (por ejemplo, datos bancarios), por lo que cualquier filtración de datos o vulnerabilidad puede ser fatal. | 20 % |
| Media | Administrativo |  Ausencia de miembros del equipo en reuniones o quedadas de trabajo | Puede haber situaciones en las que algunos integrantes del equipo no puedan asistir a las reuniones planificadas (por incompatibilidad horaria, problemas personales o técnicos). Esto puede generar descoordinación, pérdida de información y retrasos en la toma de decisiones. | 50% |
| Muy alta | De Negocio | Pérdida de dinero o mala gestión de fondos | Dado que el proyecto implica transacciones monetarias, existe el riesgo de pérdidas económicas por errores de pagos, fallos en la lógica de apuestas... Este tipo de incidentes puede comprometer la estabilidad del proyecto y la confianza de los usuarios. | 25% |
| Baja | Técnico | Fallos de rendimiento o escalabilidad | Es posible que el software o la infraestructura que lo aloja no soporte la cantidad de usuarios y peticiones de red que recibe. | 10 % |
| Alta | Técnico | Pérdida o corrupción de datos | Dada nuestra poca experiencia trabajando con bases de datos, cambios en el código relativo a ellas poco acertados pueden provocar la supresión o modificación errónea de la información de los usuarios. | 50 % |
| Muy alta | Administrativo | Mala planificación y gestión del desarrollo | La toma de decisiones de desarrollo poco acertadas o la falta de consenso para las mismas entre los miembros del grupo de trabajo pueden retrasar los avances en el desarrollo. | 80 % |
| Alta | Técnico | Fallo en la integración de componentes (API, pasarelas de pago) | Problemas con APIs de terceros o SDKs desconocidos. | 70% |
| Media | Técnico | Incumplimiento de normativas legales (juego online, protección de datos, KYC, AML) | Requiere cumplir regulaciones estrictas (como GDPR o licencias de juego). | 40% |
| Alta | Presupuestario | Ataques externos (DDoS, fraude, hackeo) | Una escasa protección contra ataques externos (ya sea propia o de los proveedores de servicios con los que trabajamos) puede propiciar la caída de servicios críticos del producto. | 70 % |
| Media | Administrativo | Rotación o pérdida de personal | Se debe contemplar la posible salida de miembros del grupo de desarrollo por causas de fuerza mayor. | 30% |
| Muy alta | Técnico | Dependencia excesiva de proveedores externos de servicios | Es muy posible que el proyecto dependa de, por ejemplo, proveedores externos de hosting y servicios comerciales de pasarelas de pago. Existe riesgo si cambian sus precios, políticas o disponibilidad. | 80% |