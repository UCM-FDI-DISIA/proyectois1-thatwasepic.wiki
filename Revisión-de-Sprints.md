# Sprint 0
-Durante este sprint, las tareas desarrolladas estuvieron principalmente orientadas a la fase introductoria del proyecto. En primer lugar, elaboramos las historias de usuario y las incorporamos en la wiki del repositorio.

-Sin embargo, tras la presentación, identificamos que las historias de usuario debían crearse de forma individual y que no debían ser tan extensas como las redactadas inicialmente. Por ello, procedimos a trasladar las historias de usuario desde la wiki hacia el apartado de issues dentro de GitHub.

-A partir de ese momento, contamos con un sistema más organizado que nos permite marcar el progreso de cada historia de usuario conforme se completa, facilitando así el seguimiento y la gestión del desarrollo del proyecto.

# Sprint I

-Durante este nuevo sprint, hemos logrado avances significativos en el desarrollo del proyecto, tanto en la parte técnica como en la gestión del mismo.

## Desarrollo del Código

-En el ámbito del desarrollo, ya se encuentra programado el menú principal y la página de inicio de sesión.

-El menú principal cuenta con cinco apartados, en los cuales se incluirán los distintos juegos que desarrollaremos. Cada uno de estos apartados contendrá su imagen representativa y una breve descripción sobre la dinámica y el objetivo del juego.

-Respecto a la página de inicio de sesión, se han implementado dos opciones:

* Registro de nuevos usuarios, destinado a quienes ingresan por primera vez, solicitando su correo electrónico, nombre de usuario y contraseña.

* Inicio de sesión, para usuarios ya registrados, quienes podrán acceder utilizando su nombre de usuario y contraseña creados previamente.

## Gestión del Proyecto en GitHub

-En cuanto a la gestión del proyecto, hemos avanzado en varios aspectos relevantes:

* Se ha definido el nombre del proyecto y diseñado su logotipo, consolidando la identidad visual del mismo.

* Se ha elaborado una _lista de gestión de riesgos_, en la cual los riesgos se clasifican según su naturaleza: administrativos, técnicos, de ventas, presupuestarios o de mercado. Para cada riesgo, se ha determinado su probabilidad de ocurrencia y su nivel de gravedad.

* Se ha desarrollado el _MVP_ (Producto Mínimo Viable), documento que detalla los elementos esenciales que debe incluir el proyecto en caso de no poder completarse en su totalidad.

-Finalmente, se ha creado un apartado en la wiki del repositorio, titulado _Guías_, donde se explican los comandos necesarios en Python para generar el enlace que permite iniciar la casa de apuestas en entorno local.

# Sprint II
## Desarrollo del Código

En este sprint se han implementado cinco nuevos juegos dentro de la plataforma: Blackjack, Carreras de Caballos, Coinflip, Ruleta y Tragaperras.

* Blackjack:
Se ha desarrollado una versión completa del clásico juego de cartas, donde el objetivo es alcanzar un valor de 21 sin pasarse. El sistema permite al jugador pedir carta, plantarse, doblar, dividir y tomar seguro, respetando las reglas oficiales. El juego cuenta con detección automática de blackjack, gestión de saldo en tiempo real, registro de estadísticas (victorias, derrotas, empates, blackjacks) y sincronización con el backend mediante peticiones a la API para registrar cada ronda.

* Carreras de Caballos:
Se ha creado un simulador interactivo de carreras con cuatro caballos (Relámpago, Trueno, Centella y Azabache), cada uno con atributos de velocidad, resistencia y multiplicador de apuesta. El jugador selecciona un caballo y realiza su apuesta antes de iniciar la carrera. El movimiento de los caballos se genera mediante una lógica de probabilidades y factores aleatorios controlados, garantizando variedad en los resultados. Al finalizar la carrera, se muestra el ganador, las ganancias o pérdidas y se actualiza el saldo del usuario en el servidor.

* Coinflip:
Se ha desarrollado un minijuego de Cara o Cruz con una interfaz visual animada en 3D que simula el lanzamiento de una moneda. El jugador selecciona su lado (cara o cruz) y define la cantidad a apostar mediante entrada manual o botones de apuesta rápida. El sistema valida el saldo disponible y bloquea nuevas acciones mientras la moneda está girando. El resultado se genera de forma aleatoria, mostrando una animación de lanzamiento y determinando si el jugador gana o pierde según su elección. Tras cada ronda, el juego actualiza en tiempo real el saldo del usuario, el último resultado, y un historial de jugadas con las cinco partidas más recientes. El juego envía cada apuesta al backend mediante una petición API que registra el resultado, actualiza el saldo y almacena las estadísticas del jugador.

* Ruleta Europea:
Se ha desarrollado una versión interactiva de la ruleta europea, con animaciones realistas de rueda y bola, tablero completo y sistema de fichas arrastrables. El jugador puede colocar apuestas internas (pleno, caballo, calle, esquina, seisena) y externas (color, par/impar, docenas, columnas, etc.), además de usar funciones especiales como duplicar, deshacer, borrar jugada o repetir última apuesta. El juego calcula automáticamente los pagos según las reglas oficiales, mostrando las ganancias, pérdidas y el nuevo saldo en tiempo real. También dispone de una animación de giro fluida que alinea la bola con el número ganador y de un registro detallado de cada tirada. El sistema se comunica con el backend mediante peticiones API para registrar apuestas, resultados y estadísticas del jugador, manteniendo sincronizado el saldo y el historial de jugadas.

* Tragaperras:
Se ha desarrollado una máquina tragaperras (slots machine) totalmente funcional con tres rodillos animados, efectos visuales dinámicos y sistema de premios basado en combinaciones de símbolos. El jugador define su apuesta y gira los rodillos, los cuales muestran resultados aleatorios con probabilidades ajustadas según el tipo de símbolo. El sistema calcula automáticamente las ganancias en función de la tabla de premios (hasta 50x) e incluye detección de combinaciones parciales de dos símbolos iguales. La interfaz ofrece animaciones de victoria, efectos de brillo, pulsos de color y confeti en premios grandes, junto con la actualización instantánea del saldo y del último resultado. El juego se integra con el backend mediante una petición API que registra cada apuesta, el resultado, las ganancias y el nuevo balance del jugador, manteniendo sincronizados los datos en tiempo real.

## Gestión del Proyecto en GitHub

Durante este sprint, en la parte de gestión del proyecto, se han realizado varios avances relevantes en el repositorio:

* Se han añadido las condiciones de aceptación del producto dentro de la página que contenía la Política de Privacidad, integrando así en un mismo documento la parte legal y los criterios de validación funcional del sistema.

* Se han incorporado las pruebas unitarias de todos los juegos implementados, con el objetivo de validar el correcto funcionamiento de las mecánicas principales, las reglas de apuestas y la actualización del saldo.

Además, se ha mantenido una gestión activa de versiones, asegurando la trazabilidad de cada nueva característica desarrollada mediante ramas específicas y revisiones colaborativas.
# Sprint III
...
# Sprint IV
...
# Sprint V Final
...