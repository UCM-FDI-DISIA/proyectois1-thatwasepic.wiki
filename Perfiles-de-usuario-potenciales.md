# Perfiles de usuarios potenciales

En este apartado se exponen algunos de los perfiles de usuario potenciales que se han identificado para nuestro proyecto acorde a la naturaleza y características del mismo, y la principal historia de usuario asociada a ellos. A cada perfil de usuario se le ha asignado un nombre ficticio para identificarlo de forma sencilla dentro del equipo de desarrollo.

A partir de los distintos perfiles de usuario expuestos, se construyen distintas historias de usuario, las cuales están organizadas como *[issues](https://github.com/UCM-FDI-DISIA/proyectois1-thatwasepic/issues?q=label%3A%22Historia%20de%20usuario%22%20-label%3ADuplicado%20-label%3AInv%C3%A1lido)* de GitHub.

> [!IMPORTANT]
> La información incluida con cada perfil de usuario **no constituye una historia de usuario** como tal. En su lugar, se usa como una "meta-historia de usuario", para posteriormente crear múltiples historias de usuario válidas en base a tal información.

---

## Paco Gómez

Paco Gómez, de 51 años, es soltero y trabaja como funcionario público con un sueldo modesto. Su vida es bastante monótona y sus relaciones sociales son escasas, más allá de su familia. Su gran afición es el baloncesto, deporte que practica como entrenador del equipo juvenil de su pueblo, donde juega su sobrino. En su tiempo libre suele ver deportes o jugar en apps de cartas y apuestas, pero siente que le falta interacción social.

`Información para historias de Usuario`

- **Descripción:** _Como usuario, quiero una aplicación interactiva con un chat en vivo que me permita conversar con personas con las mismas aficiones (como el Blackjack o apuestas deportivas) para hacer amigos, resolver dudas rápidas y compartir experiencias sin salir de la casa de apuestas._
- **Estimación de tamaño:** Como es solamente un módulo de chat en línea, que además no es imprescindible para que funcione la aplicación, estimo un tamaño M.
- **Prioridad:** Tiene una prioridad media e incluso baja, pues un chat no es imprescindible en una casa de apuestas.
- **Condiciones de aceptación:** 
   * Creación y edición de intereses, así el usuario podría chatear con otros usuarios con las mismas aficiones
   * Descubrir salas por recomendación de otros usuarios.
   * Posible instrucción de bloqueo en chat si otro usuario es molesto.
   * Pasar links a través de chats para unirte a la misma sala que otro usuario.

---

## Rocío Mendoza

Rocío tiene 24 años, es graduada en Ingenería de Telecomunicaciones y fue la mejor de su promoción. Recientemente comenzó a trabajar como ingeniera júnior en una empresa de telecomunicaciones situada en una ciudad grande, motivo por el cual ha tenido que mudarse a un piso compartido para vivir más cerca de su lugar de trabajo. Rocío aún está aprendiendo a adaptarse a la rutina laboral, por lo que, en sus ratos libres, busca actividades que le permitan desconectar. Desde hace un par de años, es muy aficionada a la ruleta, un juego de casino que le resulta especialmente emocionante, ya que combina azar con cierta estrategia de toma de decisiones. Esto le motiva a acudir un mínimo de dos veces por semana, principalmente como forma de socializar con amigos y experimentar adrenalida. No obstante, debido a su pago del alquiler y al poco tiempo que lleva recibiendo sus nuevos ingresos, así como el carácter metódico que ha heredado de su época de estudiante, Rocío es consciente de que debe ser cuidadosa con sus gastos y le gusta tener siempre control sobre ellos.

`Información para historias de usuario`

-   **Descripción.** *"Como usuario, quiero tener acceso al saldo en todo momento y poder establecer un máximo semanal de gasto, para llevar un control sobre mis apuestas."*
-   **Estimación de tamaño.** El perfil joven, aficionado a las apuestas de forma no asidua pero constante, y con preocupaciones laborales y financieras que motiven una gestión responsable de los gastos es bastante común. Además, el juego mencionado (la ruleta) es muy popular, y las funcionalidades solicitadas (acceso permanente al saldo y límites de depósito) son fundamentales debido a las políticas de juego responsable y regulaciones legales existentes. Por ello, considero que esta historia de usuario tiene tamaño XL.
-   **Prioridad.** La prioridad de esta historia de usuario es *alta*, pues la funcionalidad que describe es fundamental para la puesta en marcha del servicio desde un punto de vista legal (véase el punto anterior).
-   **Condiciones de aceptación.**
    1.  El saldo debe guardarse en la cuenta del usuario, y se debe poder visualizar de forma sencilla, en cualquier momento y desde cualquier dispositivo en el que se haya iniciado sesión.
    2.  Cualquier cambio en el saldo del usuario debe procesarse y hacerse visible en una cantidad de tiempo mínima.
    3.  Debe implementarse una función de establecimiento de límites que impida depositar una cantidad monetaria mayor a la indicada por el propio usuario en un mismo periodo temporal (diariamente, semanalmente, mensualmente, etc.).
        -   Esa cantidad depositada será acumulativa: no se permitirá depositar más de lo indicado sin importar si se ha intentado realizar en un solo movimiento monetario o en varios.
        -   Se puede contemplar la posibilidad de mostrar una notificación cuando la cantidad depositada sea cercana (pero no haya excedido) el límite.

---

## Tasio Roza Domínguez

Tasio Roza Domínguez es un joven de 19 años estudiante de Business Analytics en ICADE. Tiene padres adinerados y de estatus respetable y reconocible. De niño, iba a ver distintos eventos con su abuelo desde festivales locales de su ciudad hasta eventos más destacables. Gracias a este entorno de crecimiento casi nunca se le negó ningún capricho suyo. Su abuelo tuvo una clara influencia en él pues tomó casi todos los valores que le había enseñado entre los que destacan la prudencia y el interés de tener razón. Siente gran satisfacción en la victoria y es apasionado del azar. Su lema favorito es : “La suerte también es habilidad del jugador”. Es un gran consumidor de póker online y de carreras de caballos. Su afán por el poker lo descubrió con un grupo de amigos que empezó todo siendo una broma que prometía ser breve pero resultó de lo más contrario. El segundo, en cambio, lo hace en honor a su abuelo que falleció hace medio año.

`Información para historias de usuario`

-	**Descripción.** *“Como usuario, quiero participar activamente en ligas internas de póker online para poder mejorar mi nivel y llegar a jugar contra mis ídolos. ”*
-	**Estimación de tamaño.** Depende bastante de la cantidad de personas interesadas en la participación de personas en torneos. Si hay mucha demanda se podría incluir la creación de torneos “locales” por los mismos usuarios en vez de los dueños del casino. Se estima una camiseta de tamaño L o hasta algo más.
-	**Prioridad.** Tiene una prioridad *alta respecto determinados aspectos* como creación de usuarios , visualización de estadísticas pero media respecto a los torneos pues no siempre están incluidos en funcionalidad básica de casinos o casas de apuestas.
-	**Condiciones de aceptación.**
    1.  Debe haber una manera de registrar un usuario y luego iniciar sesión con los datos registrados.
    2.  Se debe de poder ver las estadísticas de los juegos realizados, es decir, visualizar las partidas jugadas o apuestas realizadas totales, la cantidad de ganadas con su porcentaje, los mismo con perdidas y la ganancia o deuda resultante.
    3.  Poder conectarse a los distintos torneos que se realizan.
    4.  Visualizar los torneos en los que participan determinados usuarios(ídolos).

---

## Manuel Antonio Pérez

Graduado en Psicología. Desde pequeño le han apasionado los deportes, sobre todo el fútbol, el cual practicaba casi a diario, y,  además, siempre ha encontrado una gran fuente de entretenimiento en ver a la gente competir. Actualmente, está divorciado debido principalmente a su problema con el alcohol. Por ello, a sus 35 años volvió a casa de sus padres. Manuel perdió su trabajo en el ámbito de Recursos Humanos de una empresa por ir en repetidas ocasiones ebrio a la oficina. Mientras su madre manda currículums para intentar que alguien le contrate, él lo único que hace es ir al bar a ver el fútbol y cuidar de sus dos gatos. En resumen, es una persona sedentaria que ha generado problemas de sobrepeso con el tiempo y pasa horas sentado en el sofá con el portátil, el cual tiene abierto siempre el calendario de la Liga para ver a qué hora es el siguiente partido, y, por si fuera poco, un canal de Telegram en el que se comentan cuáles son las mejores cuotas para apostar en los partidos del día.

`Información para historias de usuario`

* **Descripción:** “Como usuario, quiero estar completamente informado de cualquier novedad sobre eventos deportivos para poder hacer apuestas en base a eso.”

*  **Estimación de tamaño:** 
Para poder llevar esto a cabo es necesario ir actualizando en tiempo real todos los eventos deportivos que se van a jugar y aplicarle una cuota fija previa al inicio del partido, y además, estar adecuada a la dificultad de que eso se produzca. Debido a que sería necesario que los partidos en los que se puede apostar se vayan cambiando constantemente y enviar una notificación a aquellos usuarios que lo deseen, considero un tamaño XL.
**Prioridad:** 
Tiene una prioridad media-alta, pues las notificaciones a los usuarios no es nada importante para el funcionamiento de la aplicación; sin embargo, gran parte de la base de las apuestas deportivas está en ir actualizando los partidos y crear una cuota adecuada, por lo que al implementar su funcionalidad serían totalmente necesarias. 
*  **Condiciones de aceptación:**

   * Actualizar en tiempo real los partidos que se van a jugar, los que se están jugando y los que han terminado ya. Para, respectivamente, puedan apostar al partido que está por empezar, sepan cómo va su apuesta, y para que tengan constancia de si han ganado o perdido dinero. 
   * Introducir una opción de créditos de apuesta, en la que los nuevos usuarios apuesten con dinero “virtual”, y que, en caso de apuesta ganadora, la casa de apuesta descuente dichos créditos del beneficio total.
   * Adecuar las apuestas a la dificultad de cada acción, pues no es el mismo riesgo apostar a la victoria de un equipo de fútbol, que por así decirlo es “50/50”, que apostar a un resultado concreto. En este caso, se harían unas cuotas variables de forma exponencial según el tipo de apuesta, por ejemplo, si apostar a que un equipo hace más de x córners tiene cuota 1.2x, si en lugar de ser x fuesen 2x, pues sería cuota 1.22x, pues cuanto mayor sean los números a los que se apuestan, mayor es su dificultad. Y lo mismo podría ocurrir con el número de saques directos anotados en tenis, número de faltas en baloncesto…
   * Diseñar una casilla al crear una cuenta en la que informas si quieres recibir notificaciones de las nuevas apuestas a realizar. 
   * Saber en todo momento cual es el dinero que tienes dentro del saldo en el momento, sabiendo que el que esté siendo apostado, no es tuyo hasta que no se cumpla la apuesta. Es decir, restar el dinero del saldo en cuanto se confirme y devolverlo multiplicado por la cuota en cuanto el partido finalice, en caso de cumplirse, evidentemente.

---

## Duponcio García

Es un hombre de 72 años cuya vida gira en torno a su familia y sus pasatiempos. Aunque sus amigos se han mudado a residencias y la soledad ha tocado su puerta, disfruta de las frecuentes visitas de sus nietos, con quienes comparte historias de su juventud, especialmente su amor por el blackjack, que practicaba con sus amigos en los casinos locales. A pesar de la distancia, se siente cercano a su familia, especialmente después de aprender a usar la tablet que su hija le regaló por Navidad. Al principio, la tecnología le resultó ajena, pero pronto descubrió cómo jugar al blackjack en línea, lo que le permitió mantener viva su pasión y comunicarse más fácilmente con sus seres queridos.

`Información para historias de usuario`

* **Descripción:** "Como usuario, quiero una interfaz gráfica muy intuitiva con la que jugar cómodamente y que sea clara."

* **Estimación de tamaño:** Dado que la interfaz constituye el componente fundamental de toda la aplicación, y no únicamente del juego preferido por Duponcio, considero imprescindible otorgarle una atención prioritaria. Una interfaz gráfica bien diseñada, que garantice una experiencia de usuario fluida, accesible e intuitiva, es esencial para asegurar el éxito de esta plataforma de apuestas. En este sentido, veo apropiado optar por un tamaño  L.


* **Prioridad:** Estimo que esta sección del programa debe tener una prioridad elevada, ya que una interfaz gráfica deficiente comprometería gravemente la usabilidad del sistema en su conjunto. Por muy robustos y bien estructurados que estén los módulos internos o subprogramas, su funcionalidad quedaría deslucida o incluso inutilizada si la capa de interacción con el usuario —es decir, la interfaz— no cumple con los estándares de usabilidad, rendimiento y accesibilidad requeridos. La estabilidad y efectividad global de la aplicación dependen en gran medida de esta capa base.

* **Condiciones de aceptación:**
  * Que la faceta grafica sea fluida y facil de usar para usuarios de todas las edades a partir de 18 años.
  * Un menu principal en el que puedas elegir el juego al que quieres jugar.
  * Distintos apartados para saber el saldo que tienes, iniciar y cerrar sesion y poder ingresar y extraer el dinero.
  * Dentro del blackjack, una mesa con un número limitado de personas y un dealer que vaya repartiendo las cartas.
  * Que tenga las opciones básicas del blackjack, es decir poder doblar, dividir, pedir carta o plantarse.

---

### Alisha Lehmann

Alisha Lehmann, de 29 años, jugadora de póker profesional, se gana la vida viajando y compitiendo en los torneos más importantes del mundo. Está soltera, disfruta de la fiesta y tiene muchos pretendientes, pero su verdadera pasión es el póker. Para ella, el juego no es solo un entretenimiento, sino una profesión y un estilo de vida. Busca siempre partidas con reglas competitivas, sin limitaciones artificiales, que le permitan enfrentarse a jugadores de su nivel y mantener la emoción de los torneos internacionales. 

`Información para historias de Usuario`                                                               

* **Descripción:** “Como Alisha, quiero un modo de juego de póker sin limitaciones de apuestas, en el que las ciegas aumenten progresivamente y las posiciones de juego roten en torno al dealer en cada ronda, para experimentar una partida realista, competitiva y similar a la de los torneos profesionales.”                                  

* **Estimación de tamaño:** La funcionalidad requiere modificar varias mecánicas clave del sistema de póker dentro de la plataforma: apuestas sin límite (lo que implica revisar la lógica de validación de apuestas), incremento dinámico de ciegas y gestión automática de posiciones en relación al dealer. Son reglas fundamentales para el motor de juego, por lo que no es un simple añadido. Estimo un tamaño L, debido a la complejidad técnica que implica en la implementación.                                                                            

* **Prioridad:** Esta funcionalidad tiene prioridad alta para un perfil de usuario profesional y experimentado, ya que es clave para atraer a jugadores de alto nivel. Sin embargo, para la aplicación general de apuestas puede considerarse de prioridad media, ya que no todos los usuarios la demandarán.                                                    

* **Condiciones de aceptación:**                                                                     
  * El sistema debe permitir partidas de póker sin límite de apuesta (“No Limit”), sin restricciones máximas al subir o igualar   apuestas.    
  * Las ciegas deben aumentar automáticamente cada cierto número de rondas o tiempo, configurado en las reglas de la partida.               
  * Las posiciones de los jugadores deben rotar en cada ronda, moviéndose en relación al dealer de manera automática.                     
  * El cambio de posiciones debe visualizarse claramente en la interfaz para que todos los jugadores sepan su rol en cada ronda   (dealer, ciega pequeña, ciega grande, etc.).                                               
  * Las reglas deben replicar las condiciones estándar de los torneos profesionales, garantizando competitividad y realismo.

---

### Isabel Pino Gutiérrez

Isabel tiene 45 años y es profesora de pilates en el polideportivo municipal de su barrio. Está felizmente casada y tiene 3 hijos adolescentes. La familia está muy unida y comparte rutinas como ir a misa todos los domingos. Antes de que comenzara a formar una familia, Isabel de joven fumaba mucho. Lo dejó como hábito diario, pero sigue tomándose algún piti de manera ocasional cuando sale con sus compañeras de pilates. Además, es una gran apasionada de las películas de Tarantino y el cine de culto.

`Información para historias de Usuario`

* **Descripción:** “Como Isabel quiero recibir ofertas de uso ocasional(una promoción de viernes en la ruleta o la hora de oro en el blackjack el primer día del mes), que no exijan haber acumulado muchos puntos para poder disfrutar de la experiencia del casino sin necesidad de emplear muchas horas en ello.”

* **Estimación de tamaño:** En función de la cantidad de promociones que se quieran desarrollar esta historia de usuario variará en tamaño, pero ya que nuestro cliente más habitual no es el cliente ocasional como Isabel, diré que esta historia de usuario tiene tamaño M.

* **Prioridad:** La prioridad de esta historia de usuario es baja pues no resulta fundamental para el funcionamiento del casino.

* **Condiciones de aceptación:** 
  * Desarrollar al menos 3 promociones distintas al mes para clientes ocasionales. o A todas estas promociones se puede acceder siendo nuevo cliente. 
  * Las promociones sean avisadas por correo electrónico o mediante notificación de la aplicación.

