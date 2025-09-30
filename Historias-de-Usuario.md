# Historias de Usuario
### Paco Gómez
Paco Gómez, de 51 años, es soltero y trabaja como funcionario público con un sueldo modesto. Su vida es bastante monótona y sus relaciones sociales son escasas, más allá de su familia. Su gran afición es el baloncesto, deporte que practica como entrenador del equipo juvenil de su pueblo, donde juega su sobrino. En su tiempo libre suele ver deportes o jugar en apps de cartas y apuestas, pero siente que le falta interacción social.

`Historia de Usuario`

**Descripción:** Como Paco quiero una aplicación interactiva con un chat en vivo que me permita conversar con personas con las mismas aficiones (como el blackjack o apuestas deportivas) para hacer amigos, resolver dudas rápidas y compartir experiencias sin salir de la casa de apuestas.

**Estimación de tamaño:** Como es solamente un módulo de chat en línea, que además no es imprescindible para que funcione la aplicación, estimo un tamaño M.

**Prioridad:** Tiene una prioridad media e incluso baja, pues un chat no es imprescindible en una casa de apuestas.

**Condiciones de aceptación:** 
* Creación y edición de intereses, así el usuario podría chatear con otros usuarios con las mismas aficiones
* Descubrir salas por recomendación de otros usuarios.
* Posible instrucción de bloqueo en chat si otro usuario es molesto.
* Pasar links a través de chats para unirte a la misma sala que otro usuario.


### Rocío Mendoza

Rocío tiene 24 años, es graduada en Ingenería de Telecomunicaciones y fue la mejor de su promoción. Recientemente comenzó a trabajar como ingeniera júnior en una empresa de telecomunicaciones situada en una ciudad grande, motivo por el cual ha tenido que mudarse a un piso compartido para vivir más cerca de su lugar de trabajo. Rocío aún está aprendiendo a adaptarse a la rutina laboral, por lo que, en sus ratos libres, busca actividades que le permitan desconectar. Desde hace un par de años, es muy aficionada a la ruleta, un juego de casino que le resulta especialmente emocionante, ya que combina azar con cierta estrategia de toma de decisiones. Esto le motiva a acudir un mínimo de dos veces por semana, principalmente como forma de socializar con amigos y experimentar adrenalida. No obstante, debido a su pago del alquiler y al poco tiempo que lleva recibiendo sus nuevos ingresos, así como el carácter metódico que ha heredado de su época de estudiante, Rocío es consciente de que debe ser cuidadosa con sus gastos y le gusta tener siempre control sobre ellos.

###### Historia de usuario

-   **Descripción.** *"Como Rocío, quiero tener acceso al saldo en todo momento y poder establecer un máximo semanal de gasto, para llevar un control sobre mis apuestas."*
-   **Estimación de tamaño.** El perfil joven, aficionado a las apuestas de forma no asidua pero constante, y con preocupaciones laborales y financieras que motiven una gestión responsable de los gastos es bastante común. Además, el juego mencionado (la ruleta) es muy popular, y las funcionalidades solicitadas (acceso permanente al saldo y límites de depósito) son fundamentales debido a las políticas de juego responsable y regulaciones legales existentes. Por ello, considero que esta historia de usuario tiene tamaño XL.
-   **Prioridad.** La prioridad de esta historia de usuario es *alta*, pues la funcionalidad que describe es fundamental para la puesta en marcha del servicio desde un punto de vista legal (véase el punto anterior).
-   **Condiciones de aceptación.**
    1.  El saldo debe guardarse en la cuenta del usuario, y se debe de poder visualizar de forma sencilla, en cualquier comento y desde cualquier dispositivo en el que se haya iniciado sesión.
    2.  Cualquier cambio en el saldo del usuario debe procesarse y hacerse visible en una cantidad de tiempo mínima.
    3.  Debe implementarse una función de establecimiento de límites que impida depositar una cantidad monetaria mayor a la indicada por el propio usuario en un mismo periodo temporal (diariamente, semanalmente, mensualmente, etc.).
        -   Esa cantidad depositada será acumulativa: no se permitirá depositar más de lo indicado sin importar si se ha intentado realizar en un solo movimiento monetario o en varios.
        -   Se puede contemplar la posibilidad de mostrar una notificación cuando la cantidad depositada sea cercana (pero no haya excedido) el límite.