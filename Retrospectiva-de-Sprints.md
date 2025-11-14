# Sprint 0

Durante este sprint, los siete integrantes del equipo nos reunimos con el objetivo de diseñar los personajes que serían los protagonistas de las historias de usuario. En conjunto, definimos las características, necesidades y expectativas de cada personaje, determinando qué funcionalidades debía incorporar el programa para satisfacer sus requerimientos.

Posteriormente, se asignó un personaje a cada integrante del grupo, quien se encargó de desarrollar en mayor profundidad su respectiva historia, elaborando detalladamente las condiciones de aceptación asociadas a los requerimientos de su personaje.

Una vez completada esta etapa, el equipo volvió a reunirse para trasladar las condiciones de aceptación al sistema de issues, donde se lleva el seguimiento del desarrollo, permitiendo marcar cada tarea según su estado: implementada, en progreso o pendiente.


# Sprint I

Durante este sprint, el trabajo se centró principalmente en tareas de documentación. No obstante, también se lograron avances significativos en el desarrollo del código, entre los cuales destaca la creación del menú principal, una funcionalidad esencial para el correcto funcionamiento del proyecto. Además, se implementaron las opciones de registro e inicio de sesión, fundamentales para la interacción de los usuarios con la aplicación.

Para optimizar el trabajo en equipo, se realizó una reunión en la que se definió y distribuyó la carga laboral de la siguiente manera:

Fernando se encargó del apartado visual, realizando una búsqueda y propuesta de diferentes nombres y logotipos para el proyecto. Finalmente, el grupo seleccionó el nombre y el logotipo más adecuados para representar nuestra casa de apuestas.

Jesús se ocupó de la gestión de riesgos, elaborando un plan en el que identificó los posibles inconvenientes que podrían surgir durante el desarrollo del proyecto, estimando tanto la probabilidad de ocurrencia como la gravedad de sus consecuencias.

Clara trabajó en el marco legal, redactando las políticas de cookies, privacidad y derechos de autor (copyright).

Sergio elaboró una guía técnica de inicialización del sitio web, detallando los pasos y comandos necesarios en Python para ejecutar correctamente la página, tanto en sistemas macOS como Windows, hasta llegar a la generación del enlace de acceso al servidor. Además, fue responsable de la creación del producto mínimo viable (MVP), estableciendo la primera versión funcional del proyecto que permite validar su estructura básica y sus funcionalidades esenciales.

Román asumió la parte más técnica y práctica, desarrollando el código del menú principal, así como la funcionalidad de registro e inicio de sesión. Además, se encargó de la configuración del servidor, que permite el despliegue del enlace de la página web.

Joan colaboró en los aspectos visuales y funcionales, mejorando la estructura y el formato del menú principal para lograr una interfaz más clara, ordenada y fácil de usar.

Pablo se responsabilizó de la documentación general, registrando los avances realizados y elaborando los informes correspondientes a la revisión y retrospectiva de los sprints.

# Sprint II

Durante este sprint, el trabajo del equipo se ha centrado principalmente en el avance del desarrollo del programa, logrando implementar cinco de los seis juegos previstos para la plataforma. Además, se ha trabajado en la parte de documentación técnica, enfocándose en la creación de pruebas unitarias para verificar el correcto funcionamiento de las distintas funcionalidades desarrolladas. Estos progresos suponen un paso decisivo hacia la consolidación de la aplicación como una casa de apuestas completamente operativa y estable.

Fernando se ha encargado de crear las pruebas unitarias de dos de los juegos principales: la Ruleta Europea y el Coinflip (Cara o Cruz). Su trabajo ha permitido comprobar la estabilidad del sistema de apuestas y la correcta actualización del saldo tras cada ronda, asegurando así la fiabilidad del comportamiento de ambos juegos.

Jesús ha trabajado en la estructura interna de la aplicación, reorganizando el archivo principal app.py en varios módulos para mejorar la modularidad y la mantenibilidad del código. Además, ha sido responsable del desarrollo completo del juego Coinflip, ha actualizado las guías de la wiki para detallar el proceso de ejecución del servidor y ha realizado pequeñas mejoras en la interfaz, como la inclusión de la Ruleta en la página de inicio.

Clara ha implementado el juego de Carreras de Caballos, junto con sus pruebas unitarias y las de la Tragaperras. En este sprint, se ha centrado especialmente en que cada caballo tuviese distintas probabilidades de ganar, para que las apuestas dependan de la estrategia del jugador. Además, ha conseguido que el saldo se actualice correctamente tras cada carrera e incorporó un botón de “Help” que explica de forma clara las reglas y funcionamiento del juego.

Sergio ha desarrollado e integrado la Ruleta Europea dentro de la plataforma LogBait, creando una ruleta completamente funcional y conectada con el sistema de usuarios y estadísticas globales. Su objetivo principal ha sido mantener la coherencia visual y económica con el resto del casino. Al no existir dicho juego en el sprint anterior, tuvo que rediseñar parte de la interfaz y realizar ajustes en la integración, aunque todavía quedan algunos aspectos por perfeccionar, como la colocación de fichas y la actualización correcta del saldo.

Román se ha centrado en la implementación de la página de Tragaperras y en vincular todos los juegos con la base de datos, de modo que las estadísticas de cada usuario se muestren correctamente. Además, ha refactorizado las rutas de la aplicación para hacerlas más modulares, ha corregido diversos errores detectados durante la integración de los juegos y ha revisado el correcto funcionamiento general del sistema, garantizando la coherencia entre las distintas partes del proyecto. Finalmente, ha sido el encargado de subir el contenido actualizado al servidor externo.

Joan ha desarrollado el juego de Blackjack, asegurándose de que todas las funcionalidades operen correctamente. Ha verificado que los botones respondan como corresponde, que el saldo se actualice en tiempo real y que la lógica visual del crupier funcione según las reglas del juego, mostrando solo una de sus cartas hasta que finaliza la partida.

Por último, Pablo ha realizado las pruebas unitarias del Blackjack y ha trabajado en la documentación general del proyecto. Durante este sprint, se ha encargado de redactar las condiciones de aceptación dentro de las políticas de privacidad y copyright, además de documentar el trabajo realizado por el equipo durante las dos semanas, elaborando los informes correspondientes a la revisión y retrospectiva del sprint.

# Sprint III 
 
Durante este sprint, nos hemos centrado en avanzar de forma significativa en el desarrollo 
del sistema multijugador de la plataforma. El trabajo realizado ha permitido dar un salto 
considerable en complejidad técnica, integrando comunicación en tiempo real, salas de 
espera dinámicas, sincronización simultánea de acciones y herramientas administrativas 
para la gestión interna del sistema.   
 
Además, se ha trabajado en la mejora visual y estructural de la interfaz, la reorganización 
del código para hacerlo más modular, la documentación técnica y la creación de pruebas 
unitarias que aumentan la estabilidad del proyecto.   
 
Estos avances fortalecen la plataforma y la acercan hacia su visión final de convertirse en 
un sistema de juegos totalmente funcional y coherente, capaz de gestionar múltiples 
usuarios interactuando de forma simultánea. 
 
--- 
 
**Román** ha desempeñado un papel esencial en el desarrollo del núcleo técnico del 
sistema multijugador. Su trabajo ha comenzado por la creación de las salas de espera, 
permitiendo que los jugadores puedan agruparse, esperar rivales y coordinar sus partidas. 
Este componente ha requerido diseñar rutas específicas, gestionar el estado de las salas y 
estudiar diferentes librerías para manejar comunicación en tiempo real.  
 
Además, ha implementado la base del sistema de chat dentro de las salas, permitiendo 
enviar y recibir mensajes entre jugadores y coordinando acciones simultáneas como 
apuestas, movimientos y resultados, y todo lo mencionado lo utilizó para hacer el Coinflip 
multijugador, y conseguir finalmente el primer juego en este modo. Esto ha sido la base para 
que los demás integrantes del proyecto sean capaces de comenzar a desarrollar sus 
respectivos juegos en modo multijugador.  
 
También se ha encargado del desarrollo del panel de administrador, añadiendo funciones 
avanzadas como visualizar información interna de los usuarios, editar sus datos o 
eliminarlos del sistema.   
 
Por último, ha gestionado el despliegue en PythonAnywhere, un proceso especialmente 
complejo este sprint debido a inconsistencias en dependencias, versiones y librerías 
necesarias para el multijugador, resolviendo todos los problemas hasta completar la 
instalación. 
 
--- 
 
**Jesús** ha trabajado en la mejora estructural, visual y funcional de la plataforma, 
realizando un trabajo profundo sobre la interfaz y la organización de los archivos del 
proyecto.  Ha rediseñado completamente las páginas de inicio de sesión y registro, 
modernizando su aspecto y facilitando la interacción del usuario. También ha reestructurado 
el Dashboard para integrar en él las nuevas salas multijugador, consiguiendo una entrada 
más ordenada y coherente para los juegos.   
 
Además, ha integrado el panel de administrador dentro del perfil de superusuario, logrando 
que las herramientas administrativas sean accesibles desde un único punto del sistema. Ha 
actualizado sus estilos para que encajen perfectamente con el resto de la web, mejorando la 
uniformidad visual del proyecto.   
 
Ha añadido el logo a la página principal, implementado las páginas de Política de Privacidad 
y Términos de Uso y mostrado enlaces hacia ellas en la página de registro. Asimismo, ha 
trabajado en la actualización de los textos legales.   
En cuanto a la estructura del proyecto, ha separado elementos comunes de las plantillas 
HTML para lograr una mayor modularidad y ha reorganizado endpoints y templates para 
aportar claridad y orden al backend, haciendo el sistema más mantenible y escalable. 
 
--- 
 
**Clara** ha comenzado la implementación del modo multijugador del juego Carreras de 
Caballos. Su trabajo ha consistido en adaptar la lógica existente del juego individual para 
integrarla con el sistema de salas, sentando las bases necesarias para que varios jugadores 
puedan apostar en una misma carrera y ver los resultados de forma sincronizada. A pesar 
de no haber sido terminado completamente debido a su dificultad, se ha conseguido sentar 
la base del mismo.  
 
--- 
 
**Sergio** ha desarrollado la versión multijugador de la Ruleta. Esto ha implicado la 
sincronización de apuestas entre jugadores, la gestión del chat dentro de cada sala, la 
coordinación de la animación de la bola en tiempo real y la actualización simultánea de 
resultados y saldos.   
Además, ha desarrollado varios tests unitarios para garantizar la estabilidad del backend y 
la integridad del comportamiento de las funcionalidades principales. 
 
A nivel de GitHub, ha elaborado la Revisión Técnica Formal (RTF) de las historias de 
usuario del grupo Scrabble, contribuyendo al rigor metodológico del proyecto y apoyando el 
trabajo de otros equipos. 
 
--- 
 
**Joan** ha sido el responsable de implementar el modo multijugador del Blackjack. Su 
aportación ha incluido diseñar la sincronización de cartas, turnos, decisiones de los 
jugadores y comportamiento del crupier en tiempo real, asegurando que todos los usuarios 
vean el mismo estado en cada momento. También ha garantizado que el saldo se actualice 
de forma coherente entre jugadores y que las mecánicas visuales respondan correctamente 
en cada round de la partida, además de integrarlo en las salas y conseguir crear el chat 
dentro de la página específica del Blackjack. 
 
En la parte documental, ha realizado la RTF de la revisión, retrospectiva y planificación de 
los sprints del proyecto Veneris, contribuyendo a mantener un estándar técnico adecuado 
en la documentación entregada. 
 
--- 
 
**Pablo** ha trabajado en la de GitHub del proyecto, elaborando la Revisión Técnica Formal 
de la gestión de riesgos del proyecto Feudalia. Su trabajo ha aportado una revisión crítica y 
detallada del riesgo tecnológico, operativo y organizativo, reforzando la parte metodológica 
del proyecto global. Además ha realizado algunas pruebas unitarias, en este caso a nivel de 
código. 
 
--- 
 
**Fernando** ha realizado la revisión y retrospectiva de este Sprint III, analizando el 
rendimiento del equipo, estudiando los avances logrados, identificando puntos fuertes y 
aspectos a mejorar, lo que contribuye a mantener la organización del proyecto y a reforzar 
la transparencia del proceso de desarrollo. 
 
--- 
 
Durante este sprint, como ya se han mencionado varias veces, hemos conseguido 
implementar por fin el modo multijugador a nuestro proyecto, y, tras muchos intentos fallidos 
en servidores locales, hemos logrado que funcione el proyecto unificado, el cual es visible 
actualmente en nuestra página web https://logbait.pythonanywhere.com/ . A pesar de ser un 
gran avance que nos lleva casi al final de nuestro proyecto, quedan juegos y 
funcionalidades por implementar, como puede ser el juego del póker y el multijugador 
definitivo de Carrera de Caballos. Estas tareas que han quedado pendientes, serán 
prioridad en el siguiente sprint.  
 
Teniendo en cuenta que decidimos posponer el único juego restante(póker) al sprint IV, 
hemos logrado acabar todas las tareas que nos habíamos planteado para este sprint, 
incluyendo la RTF de los distintos grupos. 
 
Son evidentes las mejoras en la capacidad de adaptación y organización, logrando uno de 
los sprints más completos y complejos del proyecto hasta ahora.


# Sprint IV

# Sprint V