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

## Gestión del Proyecto en GitHub

Durante este sprint, en la parte de gestión del proyecto, se han realizado varios avances relevantes en el repositorio:

* Se han añadido las condiciones de aceptación del producto dentro de la página que contenía la Política de Privacidad, integrando así en un mismo documento la parte legal y los criterios de validación funcional del sistema.

* Se han incorporado las pruebas unitarias de todos los juegos implementados, con el objetivo de validar el correcto funcionamiento de las mecánicas principales, las reglas de apuestas y la actualización del saldo.

Además, se ha mantenido una gestión activa de versiones, asegurando la trazabilidad de cada nueva característica desarrollada mediante ramas específicas y revisiones colaborativas.
# Sprint II
...
# Sprint IV
...
# Sprint V Final
...