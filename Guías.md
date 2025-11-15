# Funcionamiento del servidor local

El uso del código fuente de LogBait tiene como base la creación de un servidor local Flask dentro de un entorno virtual de Python. Este proceso se realiza fundamentalmente mediante el uso de la terminal. En este documento se explican los pasos necesarios para ejecutar una instancia local de LogBait correctamente. 

## 1. Prerrequisitos

Es imprescindible, antes de comenzar, tener instalado [**Python**](https://www.python.org/downloads/) (versión **3.08 o superior**).

También es necesario disponer de una copia local del repositorio de LogBait. Para ello, basta con clonar el repositorio en la carpete que se prefiera usando `git`, ejecutando en una terminal:

``` bash
git clone https://github.com/UCM-FDI-DISIA/proyectois1-thatwasepic.git
```

o, alternativamente, descargar una copia comprimida del repositorio desde [GitHub](https://github.com/UCM-FDI-DISIA/proyectois1-thatwasepic) (dentro de la pestaña "*Code*" en la página de nuestro repositorio, abriendo el desplegable "*Code*" y pulsando en el botón "*Download ZIP*") y descomprimirla en la carpeta de elección del usuario.

## 2. Ejecución del servidor

Vamos a diferenciar, dentro de todos los sistemas operativos existentes, tres de los más utilizados actualmente, como son **Linux**, **macOS** y **Windows**.

### Linux y macOS

Comenzaremos abriendo una **terminal** (en macOS  la aplicación `Terminal.app`, y en Linux la terminal propia del entorno de escritorio que se use, como puede ser GNOME Terminal, Konsole, xterm...) en la carpeta raíz del repositorio local. Para ello, basta con introducir en la misma la ruta del repositorio:

``` bash
cd $HOME/ruta/a/copia/local/del/repositorio
```

#### Método 1: usar script de ejecución

Junto con el código fuente de LogBait, se incluye un script Bash `run_server.sh` que automatiza la creación del entorno virtual de Python, la instalación de las dependencias en el mismo y la ejecución del servidor local.

Para utilizarlo, en la terminal abierta, basta con navegar a la carpeta del servidor:

``` bash
cd src/server
```

para después ejecutar el script (otorgándole permisos de ejecución antes con `chmod +x run_server.sh`, en caso de que no los tuviese ya):

``` bash
./run_server.sh
```

#### Método 2: ejecución manual

Para ejecutar el servidor manualmente sin hacer uso del script proporcionado, se seguirán los siguientes pasos:

1.  Crear y activar el **entorno virtual**:

    ``` bash
    python 3 -m venv venv
    source venv/bin/activate
    ```

2.  Instalar **dependencias** necesarias para su funcionamiento:

    ``` bash
    pip install -r requirements.txt
    ```

3.  Inicializar el servidor local:

    ``` bash
    python3 app.py
    ```

Ahora veamos las pequeñas diferencias en el código al hacerlo en Windows, aunque la estructura de pasos es la misma.

### Windows

Comenzaremos abriendo una **terminal** en la carpeta raíz del repositorio local. Esto se puede hacer de dos formas:

-   *Método 1:* abrir la carpeta raíz del repositorio en el Explorador de archivos, hacer clic derecho en un espacio en blanco de la carpeta manteniendo pulsada la tecla <kbd>Shift</kbd>, y hacer clic en "*Abrir ventana de PowerShell aquí*".

-   *Método 2:* abrir la aplicación de terminal (tanto Windows Terminal como Símbolo del sistema (CMD) o Powershell son válidad) desde el Menú Inicio, y navegar a la carpeta raíz del repositorio local con el comando:

    ``` cmd
    cd C:\ruta\a\copia\local\del\repositorio
    ```

#### Método 1: usar script de ejecución

Junto con el código fuente de LogBait, se incluye un script PowerShell `run_server.ps1` que automatiza la creación del entorno virtual de Python, la instalación de las dependencias en el mismo y la ejecución del servidor local.

Para utilizarlo, en la terminal abierta, basta con navegar a la carpeta del servidor:

``` bash
cd src/server
```

para después ejecutar el script:

``` bash
powershell -File "run_server.ps1"
```

#### Método 2: ejecución manual

Para ejecutar el servidor manualmente sin hacer uso del script proporcionado, se seguirán los siguientes pasos:

1.  Crear y activar el **entorno virtual**:

    ``` cmd
    python -m venv venv
    .\venv\Scripts\activate
    ```

2.  Instalar **dependencias** necesarias para su funcionamiento:

    ``` cmd
    pip install -r requirements.txt
    ```

3.  Inicializar la base de datos:

    ``` cmd
    python app.py
    ```

## 3. Apertura de la instancia local

Tras realizar lo anterior, en el caso que sea la primera vez que se haga este proceso, se creará un archivo llamado `casino.db`, donde `db.create_all()` creará las tablas, donde se guardará toda la información relacionada con las acciones dentro de la página, como inicio de sesión, la fecha y hora de dicho inicio, los juegos a los que se ha metido, las jugadas realizas, etc.

Ahora basta con abrir el navegador web en la dirección **http://127.0.0.1:5000** para acceder a la instancia local de LogBait que se está ejecutando.

Para finalizar la ejecución del servidor local, en la terminal abierta, basta con presionar las teclas <kbd>Ctrl</kbd> + <kbd>C</kbd> y, en caso de que se haya ejecutado el servidor de forma manual (sin el script `run_server.sh` o `run_server.ps1`), introducir el comando:

``` bash
deactivate
```

para salir del entorno virtual Python.