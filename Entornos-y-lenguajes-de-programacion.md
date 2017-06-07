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

<details>
<summary>**Instalar y ejecutar Python en Mac OS**</summary>
1. Ve a la página oficial de [descarga de Python](https://www.python.org/downloads) y haz clic sobre **Download Python 3.6.0** (Puede que veas un número de versión diferente).
2. Cuando la descarga esté completada, abre el paquete y sigue las instrucciones. Verás un mensaje del estilo de "La instalación terminó satisfactoriamente" cuando Python se haya instalado correctamente.
3. Es romendado descargar un buen editor de texto antes de comenzar. Si eres un principiante, te sugiero utilizar [Sublime Text](https://www.sublimetext.com/2). Es gratis.
4. El proceso de instalacion es sencillo. Abre la imagen de disco de Sublime Text que has descargado y sigue las instrucciones.
5. Abre Sublime Text y ve a **File > New File** (Atajo: **CMD+N**). Entonces, guarda (**CMD+S** o **File > Save**) el fichero con extensión **.py**, por ejemplo: hola.py o primer-programa.py
6. Escribe el código y guarda de nuevo. Para principiantes, puedes copiar el código a continuación:
`print("¡Hola Mundo!")`
7. Ve a **Tool > Build** (Atajo: **CMD+B**). Verás la salida del programa en la parte inferior de la ventana de Sublime Text. ¡Enhorabuena!, has ejecutado tu primer programa en Python.
</details>

<details>
<summary>**Instalar y ejecutar Python en Windows**</summary>
1. Ve a la página oficial de [descarga de Python](https://www.python.org/downloads) y haz clic sobre **Download Python 3.6.0** (Puede que veas un número de versión diferente).
2. Cuando la descarga esté completada, abre el paquete y sigue las instrucciones. Cuando se instala Python, un programa llamado **IDLE** es instalado al mismo tiempo. Éste provee una interfaz gráfica para trabajar con Python.
3. Abre IDLE, copia el siguiente código y ejecútalo presionando _enter_. `print("¡Hola Mundo!")`
4. Para crear un fichero en IDLE ve a **File > New Window** (Atajo: **Ctrl+N**).
5. Escribe código Python (puedes copiar el código a continuación por ahora) y guarda (Atajo: **Ctrl+S**) con extensión **.py** como: hola.py o primer-programa.py
`print("¡Hola Mundo!")`
6. Ve a **Run > Run module** (Atajo: **F5**). Verás la salida del programa en la parte inferior de la ventana de Sublime Text. ¡Enhorabuena!, has ejecutado tu primer programa en Python.
</details>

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