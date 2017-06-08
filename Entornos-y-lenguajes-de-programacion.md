# Entornos y lenguajes de programación.

## Introducción a C y Processing

## Descripción del IDE para Arduino

## Entradas y salidas digitales y analógicas

## Puerto serie

## Introducción a Python

**Python** es un lenguaje de programación de propósito general, de alto nivel y orientado a objetos creado por Guido van Rossum. 
Hace uso de una sintaxis simple y fácil de usar, convirtiendo Python en un lenguaje de programación perfecto para personas que quieren aprender a programar por primera vez.
Al ser un lenguaje de propósito general, se han construido sobre él una gran variedad de aplicaciones desde desarrollo Web, computación científica y matemática a interfaces gráficas de escritorio.

### Cuatro razones para escoger Python como lenguaje de aprendizaje

1. **Sintáxis simple y elegante:** Programar en Python es divertido. Es más fácil entender y escribir código en Python. **¿Por qué?** La sintáxis resulta natural. Incluso aunque nunca hayas programado, se puede fácilmente adivinar que el programa suma dos números y los imprime. Observa el siguiente código como ejemplo:
```python
a = 2
b = 3
sum = a + b
print(sum)
# 5
```

2. **No es muy estricto:** No necesitas definir el tipo de una variable en Python. Además, tampoco es necesario usar punto y coma al final de cada línea. Python the obliga sin embargo a seguir buenas prácticas (como indentación correcta). Este tipo de características hacen el aprendizaje mucho más fácil para principiantes.

3. **Expresividad del lenguaje:** Python te permite escribir programas con mucha funcionalidad con menos líneas de código. Por ejemplo, aquí está el código fuente del [juego del Tic-Tac-Toe](http://pastebin.com/7LTkj2V5) con una interfaz gráfica y un rival artificial en menos de 500 líneas de código. Esto es sólo un ejemplo. Te sorprenderás con las cosas que puedes hacer con Python una vez aprendas lo básico.

4. **Gran comunidad y soporte:** Python tiene una gran comunidad dando soporte. Desde su página oficial hasta foros y el propio Stack Overflow.

### Instalación y primeros pasos en Python

En primer lugar hay que instalar **Python** en el sistema operativo de tu ordenador (Windows, Mac OS o Linux).

* **Instalar y ejecutar Python en Mac OS**
1. Ve a la página oficial de [descarga de Python](https://www.python.org/downloads) y haz clic sobre **Download Python 3.6.0** (Puede que veas un número de versión diferente).
2. Cuando la descarga esté completada, abre el paquete y sigue las instrucciones. Verás un mensaje del estilo de "La instalación terminó satisfactoriamente" cuando Python se haya instalado correctamente.
3. Es romendado descargar un buen editor de texto antes de comenzar. Si eres un principiante, te sugiero utilizar [Sublime Text](https://www.sublimetext.com/2). Es gratis.
4. El proceso de instalacion es sencillo. Abre la imagen de disco de Sublime Text que has descargado y sigue las instrucciones.
5. Abre Sublime Text y ve a **File > New File** (Atajo: **CMD+N**). Entonces, guarda (**CMD+S** o **File > Save**) el fichero con extensión **.py**, por ejemplo: hola.py o primer-programa.py
6. Escribe el código y guarda de nuevo. Para principiantes, puedes copiar el código a continuación:
`print("¡Hola Mundo!")`
7. Ve a **Tool > Build** (Atajo: **CMD+B**). Verás la salida del programa en la parte inferior de la ventana de Sublime Text. ¡Enhorabuena!, has ejecutado tu primer programa en Python.

 * **Instalar y ejecutar Python en Windows**
1. Ve a la página oficial de [descarga de Python](https://www.python.org/downloads) y haz clic sobre **Download Python 3.6.0** (Puede que veas un número de versión diferente).
2. Cuando la descarga esté completada, abre el paquete y sigue las instrucciones. Cuando se instala Python, un programa llamado **IDLE** es instalado al mismo tiempo. Éste provee una interfaz gráfica para trabajar con Python.
3. Abre IDLE, copia el siguiente código y ejecútalo presionando _enter_. `print("¡Hola Mundo!")`
4. Para crear un fichero en IDLE ve a **File > New Window** (Atajo: **Ctrl+N**).
5. Escribe código Python (puedes copiar el código a continuación por ahora) y guarda (Atajo: **Ctrl+S**) con extensión **.py** como: hola.py o primer-programa.py
`print("¡Hola Mundo!")`
6. Ve a **Run > Run module** (Atajo: **F5**). Verás la salida del programa en la parte inferior de la ventana de Sublime Text. ¡Enhorabuena!, has ejecutado tu primer programa en Python.

* **Instalar y ejecutar Python en Linux**
1. Python viene preinstalado en la mayoría de distribuciones Linux, tanto basadas en Ubuntu/Debian como las basadas en Red Hat/RHEL/CentOS.
2. Para comprobar si está verdaderamente instalado solo tenemos que abrir una ventana de comandos _bash_ y ejecutar `python --version`. En caso de no obtener por salida de pantalla la versión de Python, deberemos instalarla.
    + **Debian/Ubuntu:** ejecuta el comando `apt-cache search python | egrep "^python " --color` y de la salida de dicho comando (escogiendo la versión que prefiramos), instalamos el lenguaje utilizando el comando `sudo apt-get install pythonX.Y` donde _X.Y_ son el código de la versión a instalar.
    + **Red Hat/RHEL/CentOS:** ejecuta el comando `sudo yum install python` y tras el proceso de instalación, Python ya debería estar instalado. Puedes siempre comprobarlo ejecutando el comando `python --version`.
 
### Tu primer programa en Python

Comúnmente, un programa llamado "Hola Mundo" es usado para introducir un nuevo lenguaje de programación a principiantes. Un programa "Hola Mundo" es un programa simple que imprime "Hola Mundo".

Sin embargo, Python es uno de los lenguajes más fáciles de aprender, y crear un programa "Hola Mundo" es tan simple como escribir `print("Hola Mundo")`. Así que vamos a escribir un programa diferente:

#### Programa que suma dos números

```python
# Suma dos números
numero1 = 3
numero2 = 5
suma = numero1 + numero 2
print(suma)
```

#### ¿Cómo funciona este programa?

**Línea 1:** `# Suma dos números`

Cualquier línea comenzando con una `#` en Python es un comentario.

Los comentarios son usados en programación para describir el propósito del código. Esto te ayuda así como a otros programadores a entender el propósito del código. Los comentarios son completamente ignorados por intérpretes y compiladores.

**Línea 2:** `numero1 = 3`

Aquí, `numero1` es una variable. Puedes almacenar un valor en una variable. Aquí, 3 es almacenado en dicha variable.

**Línea 3:** `numero2 = 5`

De manera similar, 5 es almacenado en la variable `numero2`

**Línea 4:** `suma = numero1 + numero2`

Las variables `numero1` y `numero2` son sumados utilizando el operador **+**. El resultado de la operación es entonces almacenado en una variable llamada `suma`.

**Línea 5:** `print(suma)`

La función `print()` imprime la salida en la pantalla. En nuestro caso, imprime 8 en la pantalla.

#### Cosas importantes a recordar

Para representar una declaración en Python, una nueva línea (_enter_) es utilizada. El uso de puntos y comas al final de la declaración es opcional (al contrario de lenguajes como C/C++, Java, PHP). De hecho, es recomendado omitirlo.

En vez de llaves { }, se usa la indentación para resentar un bloque.

```python
soy_el_padre:
    soy_el_hijo:
        soy_el_nieto
    soy_otro_hijo:
        soy_otro_nieto
```

### Gestión de dependencias

Como se mencionó anteriormente, sobre la librería básica de Python se han creado gran variedad de bibliotecas que añaden funcionalidad añadida al lenguaje en gran diversidad de campos.

Python provee una fácil solución para gestionar las dependencias y las librerías que se necesitan para llevar a cabo los propósitos del programador a partir de la herramienta de gestión de dependencias **pip**.

Para instalar **pip** es necesario haber instalado Python en primer lugar como se ha explicado en secciones anteriores. A continuación solo debemos guardar el fichero [get-pip.py](https://bootstrap.pypa.io/get-pip.py) abrir una ventana de terminal en nuestro sistema operativo y ejecutar el siguiente comando desde el directorio donde hayamos guardado el fichero.

```bash
python get-pip.py
```

Una vez el programa haya instalado **pip** satisfactoriamente, podremos instalar cualquier paquete de Python (habitualmente alojados en [_Python Package Index_](https://pypi.python.org/pypi) o _PyPI_) utilizando una sencilla orden en la línea de comandos de nuestro sistema operativo tal y como se muestra a continuación:

```bash
pip install NombreDelPaquete
```

Para más información sobre cómo utilizar la herramienta **pip** podemos referirnos a su [guía de usuario](https://pip.pypa.io/en/stable/user_guide/).

## GPIO en Raspberry Pi

**GPIO (_General Purpose Input/Output_)** es un sistema de Entrada/Salida de propósito general. Se trata de una serie de conexiones que pueden ser utilizadas como entrada o salida según necesidades del desarrollador. Esta clase de pines están presentes en todos los modelos de Raspberry Pi y son la manera que ésta tiene de comunicarse con el exterior.

Todos los pines de los diferentes modelos de la Raspberry Pi son _unbuffered_, esto es, no disponen de ningún sistema de protección frente a sobrevoltajes o picos de intensidad.

Además, no todos los pines de la Raspberry Pi son iguales, como podemos ver en los siguientes puntos:

* **Pines de alimentación:** se pueden encontrar pines de 5v, 3v3 (limitados a 50mA) y tierra, que aportan la alimentación eléctrica necesaria para tus circuitos. Te pueden servir a modo de fuente de alimentación, aunque siempre puedes utilizar otra fuente de tu elección.
* **DNC (_Do Not Connect_):** son pines que no tienen función actualmente pero que en futuras implementaciones serán usados para otros fines. Este tipo de pines solo podemos encontrarlos en los modelos de Raspberry Pi más antiguos. En las actuales han sido marcados como GND (_ground_ o tierra).
* **GPIO normales:** son conexiones configurables que pueden ser programados según la necesidad del proyecto que se esté llevando a cabo.
* **GPIO especiales:** en esta clase de pines encontramos los destinados a la interfaz UART, con conexiones TXD y RXD para comunicaciones serie. También podemos encontrar otros como SDA, SCL, MOSI, MISO, SCLK, CE0, CE1, etc, de los cuales hablaremos más detenidamente.

### Esquemas GPIO según el modelo de Raspberry Pi

Como se ha indicado en la sección anterior, no todos los modelos y revisiones de Raspberry Pi disponen de los mismos esquemas GPIO. Por esta misma razón y, para ofrecerte un esquema general de cada modelo, presentamos los diagramas de pines para cada modelo disponible.

#### Model B (Rev 1.0)

[[https://github.com/danihiglesias/OpenHardwareGuide/blob/master/Resources/Images/Section-9/gpio-model-b.jpg]]

#### Model A/B (Rev 2.0)

[[https://github.com/danihiglesias/OpenHardwareGuide/blob/master/Resources/Images/Section-9/gpio-model-a-b.jpg]]

#### Model A+, B+, 2 y 3

[[https://github.com/danihiglesias/OpenHardwareGuide/blob/master/Resources/Images/Section-9/gpio-model-a-b-plus-2.jpg]]

### Control de GPIO en Raspberry Pi usando Python

Hemos realizado una breve introducción a Python debido a que es el lenguaje de programación más sencillo para programar y debido a la gran cantidad de librerías y utilidades de terceros que aporta.

Para el control de todos los puertos GPIO de nuestra Raspberry Pi utilizaremos Python como lenguaje de progrmación junto con la librería [RPi.GPIO](https://pypi.python.org/pypi/RPi.GPIO), que nos permite el acceso que necesitamos para programar los diferentes pines GPIO de la Rasberry Pi.

#### Instalación de RPi.GPIO

Tras haber instalado Python y la utilidad **pip** de gestión de dependencias, la instalación de la librería se reduce a la ejecución de un único comando:

```bash
pip install RPi.GPIO
```
Tras la ejecución y la instalación de la librería, ya estará lista para ser utilizada.

#### Ejercicio 0

En este ejercicio previo, comprobaremos si toda la instalación ha sido correcta y aprenderemos los comandos básicos para la ejecución de órdenes a través de los puertos GPIO de la Raspberry Pi.

Para este ejercicio necesitaremos:
* Dos LED
* Cable de cobre
* Dos resistencias 1KOhm
* Una placa de pruebas o _protoboard_
* Raspberry Pi

En primer lugar, conectaremos nuestros cables de alimentación, tierra y los LEDs junto con las resistencias como se puede apreciar en la figura a continuación. Además, deberemos conectarlos a la nuestra placa Raspberry Pi de manera que utilicemos **dos pines GPIO genéricos** y un único pin para **tierra**.

[[https://github.com/danihiglesias/OpenHardwareGuide/blob/master/Resources/Images/Section-9/tutorial-gpio-raspberry-pi-python-led.png]]

Una vez todo conectado, podemos proceder a hacer nuestro pequeño programa que hará parpadear alternativamente los dos LEDs sobre la placa.

1. Creamos un nuevo archivo Python: `sudo nano ejercicio0.py`
2. Importamos las librerías necesarias al comienzo de nuestro fichero (que podemos editar con el programa que prefiramos) y determinamos de qué modo van a funcionar los pines que hemos utilizado al colocar los cables sobre nuestra placa.
```python
import RPi.GPIO as GPIO # por cuestión de simplicidad
import time
GPIO.setmode(GPIO.BCM)
GPIO.setup(17, GPIO.OUT) # utilizamos el pin 17 como salida
GPIO.setup(27, GPIO.OUT) # utilizamos el pin 27 como salida
```
3. Creamos una función que ejecute un bucle que encienda y apague los LEDs.
```python
def parpadea(segundos):
    if type(segundos) is int:
        print("Ejecucion iniciada")
        iteracion = 0
        while iteracion < segundos:
            GPIO.output(17, True) # enciendo el 17
            GPIO.output(27, False) # apago el 27
            time.sleep(1) # esperamos 1 segundo
            GPIO.output(17, False) # apago el 17
            GPIO.output(27, True) # enciendo el 27
            time.sleep(1) # esperamos 1 segundo
            iteracion = iteracion + 2 # han pasado 2 segundos.
        print("Ejecucion finalizada")
        GPIO.cleanup()
    else:
        raise Exception("segundos debe ser un numero entero")
```
4. En nuestro fichero donde hemos definido la funcion descrita anteriormente, añadimos lo siguiente:
```python
if __name__ = "__main__":
    blink(segundos=30)
```
5. Ejecutamos nuestro script Python: `sudo python ejercicio0.py`