# Sprint I

### 🎯 Objetivos

En este primer sprint vamos a centrarnos en implementar las historias de usuario con prioridad **muy alta** pues son las básicas para poder empezar a desarrollar la casa de apuestas. Además, también intentaremos implementar las historias de usuario con prioridad **alta** con menor tamaño.

---

### 📋 Tareas Principales

**1. 🏗️ Desarrollo de la interfaz principal**
- Discutir el cuerpo principal donde se mostrará el contenido específico de las páginas iniciales
- Crear el encabezado común para todas las páginas de la aplicación
- Seguir la estructura mostrada en el boceto del menú principal:

![Menu_principal](https://github.com/UCM-FDI-DISIA/proyectois1-thatwasepic/blob/main/assets/bocetos/inicio_de_sesion.png)

**2. 🔐 Página de Inicio de Sesión**
- Al presionar "Iniciar sesión/Registrarse", redirigir a la página para identificarse
- Implementar la interfaz según el boceto:

![Inicio de sesión](https://github.com/UCM-FDI-DISIA/proyectois1-thatwasepic/blob/main/assets/bocetos/menu_principal.png)

**3. ⚠️ Gestión de Riesgos**
- Identificar y documentar posibles riesgos del proyecto
- Establecer medidas para minimizar o evitar los mismos. 

**4. 📄 Documentación Importante**
- Redactar el **MVP (Producto Mínimo Viable)**
- Definir los criterios de **"Terminado"**
- Comenzar la redacción del **README.md**

**5. 🌐 Evaluación de las Alternativas para Servidor**

Evaluamos distintas alternativas para gestionar el servidor:

* **_Flask_** que trabaja principalmente con python. Un proveedor excelente que proporciona este servicio es [PythonAnywhere.com](https://www.pythonanywhere.com/), en la cual vamos a probar subir las primeras versiones de nuestro proyecto.

* **_Node.js_** , en cambio trabaja con javascript. Proporciona ciertas ventajas como mejor rendimiento para muchas conexiones y usa el mismo lenguaje para el frontend y backend. Consideraremos usar [Render.com](https://render.com/) debido a su manejo accesible, eficaz y a su gratuito uso. Sin embargo, lo abarcaremos en siguientes Sprints.

**6. 🎨 Diseño y Planificación**
- Brainstorming de ideas para el diseño de próximas páginas web
- Planificación de interfaces futuras
- Consideración de los juegos que se piensan a implementar

**7. 📝 Documentación Legal**
- Redacción de la primera versión de:
  - Política de Cookies
  - Política de Privacidad  
  - Copyright

**8. 👥 Reunión de Equipo**
- Discusión de temas clave del proyecto
- Alineación de objetivos y próximos pasos

**9. Creación de futuras páginas de Wiki**
- Bibliografía
- Tutorial de uso
- Distintas guías
- FAQ

**10. Diseño de Logo y nombre**

- Hemos pensado en llamar nuestra platadorma **LogBait** con el siguiente logo:
- Está inspirado por un juego popular Clash Royal y más en concreto a un tipo determinado de mazo que tiene el mismo nombre.


---

# Sprint II
### 🎯 Objetivos

En este segundo sprint vamos a centrarnos en implementar las historias de usuario referentes a la implementación de los juegos para poder empezar a jugar.
Además, empezaremos a implementar ficheros de pruebas unitarias.

---

### 📋 Tareas Principales
**1. Desarrollo e implementación completa del juego BlackJack**
- Implementar las reglas en base a las oficiales.
- Desarrollar un apartado de ayuda con una explicación completa del mismo.
- Ajustar el sistema de puntos en base al criterio del casino.
- Implementar funcionalidad completa.

**2. Desarrollo e implementación completa de Tragaperras(Slots)**
- Redactar una breve descripción del mismo.
- Pensar en distintos coeficientes de premio en caso de victoria del jugador.
- Implementar funcionalidad completa.

**3. Desarrollo e implementación completa de Ruleta**

Objetivo: Implementar ruleta europea completa con sistema de apuestas avanzado

Características principales:

- Tablero interactivo con detección inteligente de zonas de apuesta (pleno, split, street, corner, línea)
- Sistema de fichas arrastrables con valores personalizables
- Animación realista de rueda y bola con física de giro
- Apuestas exteriores y especiales (vecinos, tiers, huérfanos)
- Gestión completa de historial y operaciones (deshacer, duplicar, repetir)

Funcionalidades clave:

- Múltiples tipos de apuesta con coeficientes oficiales
- Comunicación bidireccional con backend para gestión de balance
- Interfaz visual profesional con modo apuesta/giro
- Sistema de log de operaciones en tiempo real
- Validación de fondos y apuestas mínimas

**4. Desarrollo e implementación completa de Carreras de Caballos**

Objetivo: Desarrollar simulador de carreras de caballos con sistema de apuestas

Características principales:
- 4 caballos con atributos únicos (velocidad/resistencia/multiplicador)
- Algoritmo de probabilidades basado en características de cada caballo
- Animación visual de la carrera en tiempo real
- Sistema completo de gestión de apuestas
- Botón de ayuda integrado
- Comunicación con backend para actualización de balances

Funcionalidades clave:

- Selección de caballo y monto de apuesta
- Simulación de carrera con resultados probabilísticos
- Cálculo automático de ganancias según multiplicadores
- Reinicio completo del estado del juego

**5. Desarrollo e implementación completa de CoinFlip**

Objetivo: Implementar juego simple de lanzamiento de moneda con apuestas

Características principales:
- Animación realista de moneda giratoria en 3D
- Sistema de apuestas rápidas con botones predefinidos
- Selección visual entre cara y cruz
- Historial inmediato de jugadas

Funcionalidades clave:

- Probabilidad 50/50 entre cara y cruz
- Gestión automática de balance y actualización en tiempo real
- Efectos visuales de resultado (éxito/fracaso)
- Validación de fondos y selección previa al lanzamiento
- Integración completa con backend para registro de apuestas

**6. Comenzar el desarollo e implementacón de la página de las _estadísticas de cada usuario_**
- Organizar el tipo de información que le será útil a usuarios de la plataforma
- Implementar de manera correcta las relaciones de cada juego con la base de datos
- Implementar la página web en la que será visible toda esta parte de estadísticas
- Pensar como será la página , cuando se va a introducir el modo versus(multijugador)

**7. Hacer una página en la cual se refleja los datos de cada usuario.**
- Implementar la posibilidad de cambiar los datos personales desde este sitio web.
- Agregar un botón para añadir saldo a la cuenta para seguir jugando.

**8. Redacción de documentación complementaria**
- Las pruebas unitarias
- FAQ, tutorial de uso
- Términos de aceptación.
- Bibliografia
- Revisión del Sprint I

---

# Sprint III  
### 🎯 Objetivos

En este tercer sprint nos centraremos en **implementar los juegos en modo multijugador**, de forma que los usuarios puedan jugar entre ellos en tiempo real, comunicarse por chat y visualizar los resultados de las partidas de todos los jugadores, exceptuando la **tragaperras (Slots)**, que se mantendrá en modo individual por su naturaleza.

Además, nos centraremos en **desarrollar la cuenta de administrador** y a **optimizar la estructura del sistema y su interfaz** para mejorar el rendimiento.  

Por último, se trabajará en la **subida de estas mejoras del proyecto a la web**, permitiendo jugar desde cualquier lugar y dispositivo.

---

### 📋 Tareas Principales

**1. Diseño de un sistema de salas**
- Conseguir que los usuarios puedan crear o unirse a partidas con sus amigos.
- A través de estas salas se podrá acceder al juego previamente seleccionado.
- Se iniciará partida en cuanto haya un mínimo de 2 personas.
- El creador de la sala será el único con posibilidad de iniciar partida.

**2. Implementación del modo multijugador en BlackJack**
- Sincronizar el estado del juego en tiempo real entre todos los jugadores.  
- Añadir un chat integrado en la sala para comunicación directa.  
- Mostrar automáticamente en el chat los resultados (jugador ganador o perdedor).  
- Ajustar el backend para la gestión de apuestas, turnos y balances compartidos.  

---

**3. Desarrollo e implementación del modo multijugador en Ruleta**
- Diseñar un sistema de salas con capacidad para varios jugadores simultáneamente.  
- Implementar un tablero interactivo en el que se vean las apuestas de todos los jugadores, fácilmente diferenciables.  
- Añadir fichas arrastrables y configurables por valor.  
- Sincronizar las apuestas y resultados entre todos los jugadores conectados.  
- Integrar chat en tiempo real y mostrar los resultados de cada jugador al finalizar la ronda.  
- Asegurar la comunicación bidireccional con el backend para control de fondos y apuestas válidas.  

---

**4. Implementación del modo multijugador en Carreras de Caballos**
- Permitir que varios jugadores puedan apostar en la misma carrera simultáneamente.  
- Diseñar un sistema de salas y selección de caballos compartida.  
- Añadir chat en tiempo real dentro de cada sala.  
- Simular carreras con animaciones y resultados sincronizados para todos los participantes.  

---

**5. Implementación del modo multijugador en CoinFlip**
- Desarrollar un sistema de salas para que varios jugadores apuesten en la misma tirada.  
- Animación compartida entre todos los jugadores.  
- Incluir chat integrado para comunicación y visualización del resultado global.  
- Sincronizar el balance de cada usuario con el backend en tiempo real.  

---

**6. Desarrollo de la página de administración**
- Implementar un panel de control completo para los administradores del sistema.  
- Incluir estadísticas de uso, número de partidas jugadas, inicios de sesión y cuentas creadas, entre otros.  
- Permitir la monitorización en tiempo real de la actividad de los usuarios.  

---

**7. Reestructuración y optimización del código**
- Organizar el proyecto en módulos y paquetes según su funcionalidad.  
- Implementar estándares de buenas prácticas en el código fuente.  

---

**8. Optimización de la interfaz**
- Resolver los fallos de carga y lentitud que afectaban al normal uso.  
- Optimizar los recursos gráficos y las animaciones de los juegos.  
- Mejorar la experiencia de usuario en todos los dispositivos.  

---

**9. Subida del proyecto a la página web**
- Subir las actualizaciones del sistema a la página web para acceso desde cualquier dispositivo.  
- Probar las funcionalidades multijugador y la comunicación en tiempo real.  

---

**10. Realizar tests unitarios a nivel de código**
- Crear tests con pytest para comprobar que las funciones principales del juego funcionan correctamente.
- Se añadirán nuevos tests según vayamos creando los nuevos archivos y funcionalidades.
- Crear un documento básico que indica como llevar a prueba dichos tests.

# Sprint IV
### 🎯 Objetivos

En este sprint nos vamos a centrar en **corregir los errores cometidos en sprint anterior**, terminar ciertas partes de distintos juegos multijugador.
Implementar póker, carreras de caballos e intentar revisar otras funcionalidades para adaptarlas en servidor externo.

Se va a intentar a encontrar/solucionar la parte de multijugador, pues en local funciona perfectamente pero cuando se sube al hosting gratuito por ser algo más pesado no carga a la misma velocidad. En otras palabras, se va a intentar que funcione de manera similar(en cuanto a velocidad va a ser mejor) en servidor externo.

---

### 📋 Tareas Principales
**1. Revisar las Historias de Usuarios**
- Volver a mirar que estén bien escritas.
- Verificar que tengan criterios de aceptación mínimos 


**2. Hacer Pruebas Unitarias.**
- Realizar las pruebas unitarias de juegos faltantes
- Revisar en las que se han hecho cambios.

**3.Implementación de Póker.**
- Se va a realizar póker para ambos modos
- Se van a actualizar las estadísticas correspondientemente.

**4.Implementación de Carreras de Caballos Multijugador .**
- Proceder a implementar la versión multijugador del mismo.
- Relacionar la base de datos.

**5.Implementación de Quiniela.**
- Proceder al desarrollo de quiniela.
- Relacionar lo correspondiente a base de datos y estadísticas.

**6.Arreglar los fallos encontrados.**
- Corregir fallos encontrados a última hora del Sprint.

**7. Consolidar el diseño de las páginas.**
- Implementación homogénea de los estilos en casi todas las páginas
- Modularización de juegos en multijugador(salas)

**8.Migración a Render en vez de PythonAnywhere.**
- Debido a uso limitado de CPU en PythonAnywhere pasar a Render
- Implementar una base de datos en Render para almacenar información.

**9.Implementación de mensajes motivacionales**
- Aparición de diferentes mensajes tras varias derrotas consecutivas
- Inclusión en todos los juegos

**10.Revisar los documentos del proyecto.**
- Revisar los documentos legales del proyecto.
- Revisar y corregir la gestión de riesgos.
- Adecuar planificación,retrospectiva y revisión del Sprint.

# Sprint V - Final
*Próximamente...*

---

**✨ Estado:** En progreso | **🎯 Sprint activo:** Sprint III