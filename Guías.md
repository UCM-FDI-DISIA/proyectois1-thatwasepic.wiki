# 1. Funcionamiento del servidor local

Nuestro proyecto, en principio, tiene como base la creación de un servidor local, a través de diferentes comandos en la terminal. Para ello, se realizará una serie de pasos para facilitarlo. 

Es imprescindible antes de comenzar, tener descargado, al menos, **Python 3.08 o superior** y tener descargado los archivos dentro de la misma carpeta. 

Vamos a diferenciar dentro de todos los sistemas operativos existentes, dos de los más utilizados actualmente, como son **MacOS** y **Windows**.

##  MacOS

**1. Abrir Terminal y entrar a la carpeta del proyecto, poniendo lo siguiente:**

_cd *la ruta hasta la carpeta donde se encuentran los archivos*_

**2. Crear y activar el entorno virtual:**

_python3 -m venv venv_

_source venv/bin/activate_

**3. Instalar dependencias necesarias para su funcionamiento:**

_pip3 install -r requirements.txt_

**4. Inicializar la base de datos:**_

_python3 app.py_

Ahora veamos las pequeñas diferencias en el código al hacerlo en Windows, aunque la estructura de pasos es la misma.

## Windows

**1. Abrir CMD y entrar a la carpeta del proyecto, poniendo lo siguiente:**

_cd *C:la ruta hasta la carpeta donde se encuentran los archivos*_

**2. Crear y activar el entorno virtual:**

_python -m venv venv_

_.\venv\Scripts\activate_

**3. Instalar dependencias necesarias para su funcionamiento:**

_pip install -r requirements.txt_

**4. Inicializar la base de datos:**

_python app.py_

En ambos pasos 4 y últimos, en el caso que sea la primera vez que se haga este proceso, se creará un archivo llamado casino.db, donde db.create_all() creará las tablas, donde se guardará toda la información relacionada con las acciones dentro de la página, como inicio de sesión, la fecha y hora de dicho inicio, los juegos a los que se ha metido, las jugadas realizas, etc.

Ahora solo habría que abrir el navegador en la página **_http://127.0.0.1:5000_**.

Ya una vez dentro de la página, te pedirá que te registres o inicies sesión, y al hacerlo podrás apostar dentro de los distintos juegos.

Finalmente, si queremos parar el servidor utilizaremos el comando **Ctrl + C**. 

**Para salir del venv se pone en el CMD o Terminal:**
_deactivate_
