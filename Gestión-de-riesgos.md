# Gestión de riesgos

En este apartado trataremos los distintos riesgos que pueden surgir a lo largo del desarrollo del proyecto, y abordaremos las posibles soluciones frente a ellos o mecanismos de minimización de los daños de los mismos.

## Riesgos potenciales identificados

| Gravedad | Tipo | Riesgo | Descripción | Probabilidad |
|--:|:---:|:-------:|:-----------------------|--:|
| Alta | Administrativo | Retrasos por falta de experiencia en las tecnologías usadas | El proyecto se desarrolla en una modalidad (programación web) y lenguaje de programación (Java, HTML, JavaScript), y emplea conocimientos (redes, bases de datos, etc.) sobre los que se tiene escasa o nula experiencia de trabajo. Esto podría afectar a la productividad en el desarrollo del mismo. | 70 % |
| Muy alta | Técnico | Vulnerabilidades de seguridad | El producto maneja información personal especialmente sensible (por ejemplo, datos bancarios), por lo que cualquier filtración de datos o vulnerabilidad puede ser fatal. | 20 % |
| Media | Administrativo |  Ausencia de miembros del equipo en reuniones o quedadas de trabajo | Puede haber situaciones en las que algunos integrantes del equipo no puedan asistir a las reuniones planificadas (por incompatibilidad horaria, problemas personales o técnicos). Esto puede generar descoordinación, pérdida de información y retrasos en la toma de decisiones. | 50% |
| Muy alta | De Negocio | Pérdida de dinero o mala gestión de fondos | Dado que el proyecto implica transacciones monetarias, existe el riesgo de pérdidas económicas por errores de pagos, fallos en la lógica de apuestas... Este tipo de incidentes puede comprometer la estabilidad del proyecto y la confianza de los usuarios. | 25% |
| Baja | Técnico | Fallos de rendimiento o escalabilidad | Es posible que el software o la infraestructura que lo aloja no soporte la cantidad de usuarios y peticiones de red que recibe. | 10 % |
| Alta | Técnico | Pérdida o corrupción de datos | Dada nuestra poca experiencia trabajando con bases de datos, cambios en el código relativo a ellas poco acertados pueden provocar la supresión o modificación errónea de la información de los usuarios. | 50 % |
|  |  | Mala planificación y gestión del desarrollo | La toma de decisiones de desarrollo poco acertadas o la falta de consenso para las mismas entre los miembros del grupo de trabajo pueden retrasar los avances en el desarrollo. |  |
|  |  | Fallo en la integración de componentes (API, pasarelas de pago) | Problemas con APIs de terceros o SDKs desconocidos. |  |
|  |  | Incumplimiento de normativas legales (juego online, protección de datos, KYC, AML) | Requiere cumplir regulaciones estrictas (como GDPR o licencias de juego). |  |
|  |  | Ataques externos (DDoS, fraude, hackeo) | Una escasa protección contra ataques externos (ya sea propia o de los proveedores de servicios con los que trabajamos) puede propiciar la caída de servicios críticos del producto. |  |
|  |  | Rotación o pérdida de personal | Se debe contemplar la posible salida de miembros del grupo de desarrollo por causas de fuerza mayor. |  |
|  |  | Dependencia excesiva de proveedores externos de servicios | Es muy posible que el proyecto dependa de, por ejemplo, proveedores externos de hosting y servicios comerciales de pasarelas de pago. Existe riesgo si cambian sus precios, políticas o disponibilidad. |  |