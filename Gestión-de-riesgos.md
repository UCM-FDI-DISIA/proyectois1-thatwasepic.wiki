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

### Orden de prioridad

En base al orden de gravedad $g$ y a la probabilidad $p$ que tiene cada riesgo, se calcula su prioridad $P$ de acuerdo con la siguiente ecuación:

$$
    P = \frac{g + p}{2}
$$

para así asignarles una representación textual más simplificada en base a este criterio:

$$
    \text{Prioridad} = \begin{cases}
        \text{Muy alta} & \text{si } P \geq 0.75 \\
        \text{Alta} & \text{si } 0.5 \leq P < 0.75 \\
        \text{Media} & \text{si } 0.25 \leq P < 0.5 \\
        \text{Baja} & \text{si } P < 0.25
    \end{cases}
$$

Los valores de probabilidad podrán ser cualquier real $p \in [0,1]$, a poder ser representable con un porcentaje (que es como se indica para cada riesgo en el apartado siguiente), y los valores de gravedad son discretos: $g \in \{0.25, 0.5, 0.75, 1\}$. A continuación se describe cómo interpretar los valores de gravedad $g$ de cada riesgo.

#### Orden de gravedad

1.  **Crítico ($g = 1$):** riesgos de gravedad máxima que, en caso de no gestionarse debidamente, implicarían la muerte del producto en el mercado. Sus planes de mitigación deben estar *perfectamente elaborados* (y, a ser posible, constar de una solución alternativa o plan B en caso de que la solución deseable no sea aplicable) y listos para aplicarse de inmediato.
2.  **Grave ($g = 0.75$):** riesgos que podrían dañar seriamente la reputación del producto y provocar una pérdida significativa de usuarios (~40 %), pero que no implican su muerte inmediata.
3.  **Considerable ($g = 0.5$):** riesgos que pueden conllevar una pérdida notable de usuarios (~10 %), aunque no necesariamente por daños en la reputación, sino por no adaptarse a las necesidades de los usuarios.
4.  **Leve ($g = 0.25$):** riesgos cuyo impacto es perceptible, pero de los cuales la recuperación es relativamente sencilla.

## Riesgos potenciales identificados

| Gravedad | Tipo | Riesgo | Descripción | Probabilidad |
|--:|:---:|:-------:|:-----------------------|--:|
| Grave | Administrativo | **Retrasos por falta de experiencia en las tecnologías usadas** | El proyecto se desarrolla en una modalidad (programación web) y lenguaje de programación (Java, HTML, JavaScript), y emplea conocimientos (redes, bases de datos, etc.) sobre los que se tiene escasa o nula experiencia de trabajo. Esto podría afectar a la productividad en el desarrollo del mismo. | 70 % |
| Crítico | Técnico | **Vulnerabilidades de seguridad** | El producto maneja información personal especialmente sensible (por ejemplo, datos bancarios), por lo que cualquier filtración de datos o vulnerabilidad puede ser fatal. | 20 % |
| Considerable | Administrativo | **Ausencia de miembros del equipo en reuniones o quedadas de trabajo** | Puede haber situaciones en las que algunos integrantes del equipo no puedan asistir a las reuniones planificadas (por incompatibilidad horaria, problemas personales o técnicos). Esto puede generar descoordinación, pérdida de información y retrasos en la toma de decisiones. | 50% |
| Crítico | Administrativo | **Pérdida de dinero o mala gestión de fondos** | Dado que el proyecto implica transacciones monetarias, existe el riesgo de pérdidas económicas por errores de pagos, fallos en la lógica de apuestas... Este tipo de incidentes puede comprometer la estabilidad del proyecto y la confianza de los usuarios. | 25% |
| Leve | Técnico | **Fallos de rendimiento o escalabilidad** | Es posible que el software o la infraestructura que lo aloja no soporte la cantidad de usuarios y peticiones de red que recibe. | 10 % |
| Grave | Técnico | **Pérdida o corrupción de datos** | Dada nuestra poca experiencia trabajando con bases de datos, cambios en el código relativo a ellas poco acertados pueden provocar la supresión o modificación errónea de la información de los usuarios. | 50 % |
| Grave | Administrativo | **Mala planificación y gestión del desarrollo** | La toma de decisiones de desarrollo poco acertadas o la falta de consenso para las mismas entre los miembros del grupo de trabajo pueden retrasar los avances en el desarrollo. | 80 % |
| Consideravle | Técnico | **Fallos en la integración de componentes externos** | Problemas con APIs de terceros (como, por ejemplo, pasarelas de pago) o SDKs desconocidos. | 40 % |
| Crítico | De ventas | **Incumplimiento de normativas legales** | Es necesario en todo momento cumplir con la legislación vigente de los países donde se ofrezca este producto, especialmente en materia de apuestas y protección de datos, la cual es estricta (por ejemplo, el RGPD europeo o licencias de juego). | 40 % |
| Crítico | Técnico | **Ataques externos** | Una escasa protección contra ataques externos como DDoS o hackeos (ya sea propia o de los proveedores de servicios con los que trabajamos) puede propiciar la caída de servicios críticos del producto. | 25 % |
| Considerable | Administrativo | **Rotación o pérdida de personal** | Se debe contemplar la posible salida de miembros del grupo de desarrollo por causas de fuerza mayor. | 30 % |
| Considerable | Presupuestario | **Dependencia excesiva de proveedores externos de servicios** | Es muy posible que el proyecto dependa de, por ejemplo, proveedores externos de hosting y servicios comerciales de pasarelas de pago. Existe riesgo si cambian sus precios, políticas o disponibilidad. | 70 % |
| Grave | De mercado | **Aparición o popularización de servicios similares de competidores** | En caso de que otras casas de apuestas *online* se popularicen, es posible perder usuarios, especialmente si estas ofrecen más funcionalidades o mejores condiciones que nuestro producto. | 70 % |
| Grave | Presupuestario | **Falta de infraestructuras o recursos económicos** | Dado que los recursos de los cuales dispone este equipo son limitados, ha de comtemplarse la posibilidad de no poder adquirir servicios externos para el funcionamiento del producto (por ejemplo, hosting). | 60 % |
| Grave | Administrativo | **Escasez de tiempo para el desarrollo** | Debido a la naturaleza de este producto como proyecto académico desarrollado paralelamente al estudio de otras asignaturas en el curso universitario, el tiempo disponible para el desarrollo del mismo es limitado y puede verse reducido en ocasiones (por ejemplo, fechas con múltiples exámenes). | 90 % |

## Planes de gestión de riesgos

Para cada uno de los riesgos, se han diseñado tres planes:

-   **Estrategias de prevención.**
    -   Se aplica antes de que ocurra el riesgo.
    -   Tiene el objetivo de evitar que este ocurra.
-   **Plan de mitigación.**
    -   Se aplica durante el riesgo o antes de su aparición inminente.
    -   Tiene el objetivo de reducir el impacto del mismo.
-   **Plan de contingencia.**
    -   Se aplica posteriormente a que suceda el riesgo.
    -   Tiene el objetivo de recuperarse del impacto y reducir las posibles pérdidas.

Estos se detallan para cada riesgo potencial en la tabla a continuación.

| Riesgo | Estrategias de prevención | Plan de mitigación | Plan de contingencia |
|--:|:--|:--|:--|
| **Retrasos por falta de experiencia en las tecnologías usadas** | Capacitación básica previa; reparto de tareas según fortalezas; documentación constante. | Uso de tecnologías sencillas y reutilización de código. | Redistribuir tareas importantes a quienes dominen mejor la materia. |
| **Vulnerabilidades de seguridad** | Aplicar buenas prácticas (p. ej. encriptación, HTTPS). | Revisiones de código; pruebas internas. | Desconectar servicios afectados; restaurar copias de seguridad; aplicar parches de seguridad faltantes. |
| **Ausencia de miembros del equipo en reuniones o quedadas de trabajo** | Comunicación constante. | Decidir suplentes o responsables secundarios en el grupo. | Reorganizar entregas y reasignar temporalmente tareas. |
| **Pérdida de dinero o mala gestión de fondos** | Simular operaciones financieras. | Revisar exhaustivamente la lógica de pagos antes del lanzamiento al público. | Suspender temporalmente el sistema de apuestas y notificar a los usuarios. |
| **Fallos de rendimiento o escalabilidad** | Tests con alta carga de peticiones/consultas de red. | Comprobación frecuente del rendimiento. | Migrar temporalmente a servidores más potentes; reducir funcionalidades. |
| **Pérdida o corrupción de datos** | Copias de seguridad automáticas. | Revisión del código responsable de os datos. | Restaurar última copia de seguridad válida. |
| **Mala planificación y gestión del desarrollo** | Reuniones semanales; tablero Kanban en GitHub; objetivos (historias de usuario) claros. | Ajuste de prioridades. | Ampliar plazos internos; reducir alcance del proyecto. |
| **Fallos en la integración de componentes externos** | Estudiar documentación oficial antes de implementar. | Probar entornos sandbox antes del despliegue. | Buscar alternativa o proveedor distinto. |
| **Incumplimiento de normativas legales** | Revisar legislación vigente y políticas de privacidad. | Consultar a personas con conocimientos legales. | Suprimir temporalmente funciones que incumplan. |
| **Ataques externos** | Firewalls, autenticación robusta, límites de intentos. | Monitorear conexiones y aplicar medidas anti-ataques. | Bloquear IPs sospechosas; restaurar copias de seguridad. |
| **Rotación o pérdida de personal** | Documentar objetivos, tareas, código y otros detalles técnicos; trabajar siempre con control de versiones (Git). | Distribuir conocimientos entre varios miembros. | Reasignar tareas importantes a otros miembros del grupo. |
| **Dependencia excesiva de proveedores externos de servicios** | Considerar distintas alternativas de proveedores. | Realizar y conservar copias locales esporádicas de los datos. | Migrar a otro proveedor o algún plan temporal gratuito. |
| **Aparición o popularización de servicios similares de competidores** | Análisis de los competidores; propuestas y funcionalidades únicas. | Mejorar experiencia de usuario y añadir funciones diferenciadoras. | Reorientar el público objetivo o el marketing. |
| **Falta de infraestructuras o recursos económicos** | Uso de servicios gratuitos o planes de estudiantes. | Priorizar gastos en infraestructura esencial. | Reducción de funcionalidades no críticas (priorización del MVP). |
| **Escasez de tiempo para el desarrollo** | Planificación realista y control semanal de avances; desarrollo más intensivo en periodos de menor carga académica. | Redefinir alcance para cumplir plazos. | Reparto intensivo de tareas y apoyo entre miembros. |
