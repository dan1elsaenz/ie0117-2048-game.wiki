<!-- PROJECT LOGO -->
<br />
<div align="center">
  <a href="https://github.com/DanielSaenz11/IE0117-2048-game">
    <img src="https://github.com/DanielSaenz11/IE0117-2048-game/blob/main/images/2048.png" alt="Logo" width="80" height="80">
  </a>

<h1 align="center">Proyecto de final de curso - Programación bajo plataformas abiertas IE-0117</h1>

  <p align="center">
    Programa interactivo del juego 2048 en lenguaje de programación C.
    <br />
    
</div>

## Colaboradores
- **Daniel Alberto Sáenz Obando** - C37099
- **Elsa Valeria Roman Astua** - C26910
- **Rodrigo Madrigal Montes** - C24458



<!-- PROJECT SHIELDS -->
<!--
*** I'm using markdown "reference style" links for readability.
*** Reference links are enclosed in brackets [ ] instead of parentheses ( ).
*** See the bottom of this document for the declaration of the reference variables
*** for contributors-url, forks-url, etc. This is an optional, concise syntax you may use.
*** https://www.markdownguide.org/basic-syntax/#reference-style-links

<!-- ABOUT THE PROJECT -->
# Acerca del proyecto
El presente proyecto del curso IE0117 - Programación bajo Plataformas Abiertas de la Universidad de Costa Rica consiste en la implementación del juego 2048 en lenguaje de programación C. Para el desarrollo del programa, fue necesario la segmentación de las funcionalidades requeridas para implementar una solución modular, que sea escalable y facilite la corrección de errores o cambios en el código. Por ende, se crearon 4 archivos de C, divididos por propósito, así como 3 archivos *headers* que contienen la declaración de las funciones y *data types* empleados. Los archivos de código se describen a continuación:

* `main.c`: Coordina la inicialización de recursos gráficos, la lógica del juego y la interacción con el usuario a través de **SDL** y **SDL_ttf**. 

* `movement.c`: Contiene las funciones específicas para manejar el movimiento y la fusión de las casillas propias del juego 2048.

* `game-logic.c`: Contiene las funciones esenciales para gestionar la lógica del juego 2048, incluyendo la inicialización del tablero, la generación de nuevas casillas y la verificación del estado del juego (ganar o perder).

* `gui.c`: Contiene las funciones necesarias para el manejo de la interfaz grafica del juego 2048 mediante el uso de la librería **SDL2**.

***

### Objetivo general

Crear un programa interactivo del juego 2048 en el lenguaje de programación C, por medio del uso de la biblioteca *open source* SDL2 para la interfaz gráfica del proyecto.

### Objetivos específicos

1. Implementar una lógica de programación propia del juego 2048 que incluya el manejo de condiciones de victoria y derrota, los movimientos posibles para el jugador y la combinación de casillas.
2. Diseñar una interfaz gráfica con la biblioteca **SDL2** para la interacción con el usuario, donde se muestre la puntuación y tiempo transcurrido en el juego.
3. Documentar detalladamente el proyecto, la instalación de la biblioteca utilizada, la compilación del programa y la ejecución en el repositorio de GitHub destinado para este propósito.

## Alcances

1. **Interfaz gráfica simple**
    - Animaciones sencillas de unión de casillas
    - Puntuación y puntuación máxima arriba del tablero
    - Tiempo jugado
2. **Plataforma:** Linux
3. **Tablero**
    - 3-5 casillas por lado
4. **Input del usuario**
    - Flechas del teclado

## Bibliotecas a utilizar:

### Bibliotecas estándar de C
1. `time.h`
    - Rastreo del tiempo transcurrido durante el juego y generación de la posición de nuevas casillas.

### Bibliotecas de **SDL2**
1. `SDL2/SDL.h` 
    - Para la generación de una ventana que funcione como interfaz gráfica del juego. La biblioteca proporciona funciones y tipos de datos que proporcionan una capa de abstracción para gráficos, sonido y entrada.
2. `SDL2/SDL_ttf.h`
    - Para el soporte de la fuente TrueType en **SDL2**. Se utilizó para añadirle una tipografía especial a la interfaz gráfica.

# Implementación

Se estructuró el proyecto de tal forma que posee los siguientes directorios para dividir los archivos utilizados:
- `src`
- `include`
- `build`

En el directorio `src`, se incluyó el código fuente del programa; es decir, los archivos con extensión `.c`, con las definiciones de las funciones y el archivo `main.c`, el cual corresponde al punto de entrada al ejecutarlo. Entonces, este directorio contiene a los archivos: `main.c`, `game-logic.c`, `gui.c` y `movement.c`.

El directorio `include` contiene los archivos de cabecera o *header files*, que incluyen las declaraciones de las funciones y *data types* específicos. De esta forma, el presente directorio abarca los siguientes archivos: `game-logic.h`, `gui.h` y `movement.h`. En el primero, se encuentra la declaración de las funciones del archivo `game-logic.c`, así como la declaración del *data type* `struct Game`, para almacenar las variables de `puntuacion`, `tablero`, `tamanoTablero`. El archivo `gui.h` posee la declaración de la función utilizada para el renderizado de la ventana del tablero. Finalmente, `movement.h` tiene la declaración de las funciones del movimiento y fusión de casillas. Para todos los archivos *header* mencionados, se implementaron directivas de preprocesador para evitar la doble inclusión de cierto archivo, por ejemplo.

En el directorio `build`, se incluyó el archivo `meson.build` para la construcción del proyecto y la inclusión de las dependencias utilizadas, en este caso, la biblioteca de **SDL2**.

Además, se implementó un struct denominado `ErrorCode` para el manejo de errores en el programa. Entre los errores que abarca, se encuentran punteros a `NULL`, fallos al reservar memoria dinámica y el caso en el que no hay errores.

## `game-logic.c`

Como nota general para las funciones que reciben un puntero `Game* game`, se implementaron *pointer guards* para validar el argumento ingresado y que no se vaya a acceder a memoria no disponible.

- `checkSize()`

Esta función se utiliza para solicitarle al usuario por medio de la terminal, el tamaño del tablero sobre el que desea jugar; es decir, valida la entrada, verifica que esta sea un número entero entre 3 y 5.

La implementación consiste en que por medio de un `while` se repite el mensaje de input al usuario. Si se ingresa una entrada con las características solicitadas, entonces se sale del loop. En caso contrario, se imprime un mensaje de error, se limpia el buffer de entrada y se vuelve a solicitar la entrada.

Se utilizó el valor de retorno de la función `scanf()` para validar el tipo de dato ingresado por el usuario. Luego por medio de la lógica condicional, se verificó el rango numérico de interés.

- `checkTecla()`

Esta función sigue una lógica similar a `checkSize()`. Tiene el propósito de validar la entrada del usuario cuando se ejecuta el juego dentro de la terminal para efectos de *debugging*. Verifica que la entrada ingresada por el usuario corresponda a los caracteres `'u'`, `'d'`, `'l'`, `'r'`, para mover las casillas en la dirección arriba, abajo, izquierda o derecha, respectivamente. 

- `init_board(Game* game)`

La presente función recibe como argumento un puntero al struct Game* game. Se encarga de inicializar el tablero, por medio de la reservación de memoria dinámica, con base en la entrada numérica ingresada en la función `checkSize()`. Se utilizaron punteros dobles y sencillos para reservar la memoria de las filas y columnas, respectivamente.

De igual manera, se verifica que el proceso de reservación de memoria dinámica no retorne `NULL`, en caso de que hayan habido errores. En el caso contrario, se le asigna un valor de 0 a la casilla `game->tablero[i][j]`.

Además, se inicializa la variable de `game->puntuacion = 0`. Esta variable se modifica al fusionar casillas para rastrear el progreso del jugador durante la partida.

- `printTablero(Game* game)`

Esta función se encarga de imprimir el tablero en la terminal para propósitos de *debugging* de la lógica del juego implementada y de los movimientos y fusión de las casillas.

Recibe como argumento un puntero al struct Game* game. Por medio de un ciclo `while`, recorre cada entrada de la matriz de memoria dinámica y las imprime en la terminal en forma de pseudo-tablero.

- `addCasillaRandom(Game* game)`

La presente función tiene el propósito de añadir una casilla random en el tablero entre las casillas vacías disponibles. Recibe el puntero al struct `Game* game` definido dentro de `main.c`.

La implementación consiste en que se declaró una variable `int casillasVacias = 0`, la cual se utiliza para rastrear el número de casillas vacías. En caso de que la variable sea 0, se tiene que no se pueden agregar más casillas, pues si no se realiza un movimiento correcto, se pierde.

Ahora bien, para el cálculo de la posición de la nueva casilla aleatoria, se genera un número aleatorio entre 0 y `casillasVacias-1`. Para el cálculo del valor de la casilla nueva, se genera un número aleatorio que da dos posibilidades: 2 o 4, como son las reglas del juego. Para esto, se utilizó la función `rand()` propia de la biblioteca `time.h`.

Para agregar la casilla aleatoria en la posición calculada, se emplea una lógica que consiste en que se recorre el tablero completo, por cada casilla vacía que se encuentra, se reduce en 1 el valor de la variable `casillasVacias`. Por lo que, cuando la variable en cuestión es 0, significa que se alcanzó la casilla deseada y actualiza al valor aleatorio generado (2 o 4).

- `checkPerder(Game* game)`

La función en cuestión se encarga de verificar si hay casillas vacías o no dentro del tablero para determinar si se perdió la partida o no. Recibe como argumento un puntero al struct Game* game.

Se inicializa una variable `int casillasVacias = 0`. Luego, se recorre el tablero con un `for` loop anidado dentro de otro `for` loop. Para cada casilla que tiene un valor de 0, se incrementa el valor de la variable en uno. 

En cuanto a los valores de retorno de la función, se tiene que en caso de que no hayan casillas vacías, se retorna 1; es decir, se perdió el juego. Si hay casillas vacías, entonces se retorna 0, lo cual indica que todavía no se ha perdido la partida. 

- `actualizarPuntuacion(Game* game, int puntuacion)`

Esta función, como lo indica su nombre, actualiza el valor de la variable `game->puntuacion` con la puntuación ingresada como argumento, al sumarla al valor previo obtenido. Entonces, recibe como argumento un puntero `Game* game` al struct generado en el `main.c` para almacenar la información de la partida.

- `freeTablero(Game* game)`

La presente función tiene la funcionalidad de liberar la memoria dinámica reservada en la función `init_board()`. Entonces, se recorre cada una de las columnas del tablero y se libera la memoria en cuestión, por medio de la función `free()` de stdio.h. Finalmente, se libera la memoria reservada para las filas.

## `movement.c`
 - `moverCasillas(Game* game, char direccion)`

Esta función se encarga de mover las casillas no nulas hacia una dirección dada por el argumento `direccion` que recibe. También, recibe un puntero `Game* game` que contiene la información del juego.

Entonces, se implementó esta función de tal forma que tiene una variable `casillasMovidas`, que aumenta su valor siempre que se mueva una casilla dentro del tablero. Luego, por medio de un `switch` se valida la dirección de movimiento y se emplea un `for` loop anidado dentro de otro `for` loop, para recorrer el tablero en una dirección específica. Para todas las direcciones, se verifica con cada repetición de los loops que la posición actual sea distinta de 0; en caso de serlo, se tiene que mover el valor de esta casilla hacia la dirección indicada, siempre que la casilla que esté siguiente a la presente sea igual a 0 (permita el movimiento). Se mueve las casillas posibles por medio de un `while` loop, al colocar como condición de terminación la fila o columna actual (dependiendo de la dirección). Como el máximo movimiento sería que se mueva de un extremo a otro, entonces se le asigna el valor de la fila o columna actual a `filaObjetivo` o `columnaObjetivo`. Esta variable es reducida en 1 en cada repetición. Entonces el loop tiene como condiciones de terminación que esta variable sea mayor que 0, para que no se haya salido de los límites de la matriz, así como que, la siguiente casilla sea 0. En caso de que se cumplan estas condiciones, se le asigna el valor de la siguiente casilla de la actual, y la actual se coloca en 0.


- `fusionarCasillas(Game* game, char direccion)`

La presente función recibe un puntero `Game* game` y un carácter con la dirección de movimiento `'u'`, `'d'`, `'l'`, `'r'`. Entonces, la funcionalidad que se implementa consiste en la fusión de casillas del mismo valor contiguas entre sí en la dirección ingresada.

Para ello, se tienen las variables de `filaInicio`, `filaAvance`, `columnaInicio`, `columnaAvance`, `filaLimite` y `columnaLimite`, las cuales por medio de un `switch (direccion)`, se cambia su valor al requerido para la dirección de movimiento específica. 

Luego, se recorre el tablero por medio de un ciclo `for` anidado dentro de otro ciclo `for`, para los cuales se utilizan las variables anteriores para determinar cómo se recorre el tablero. El valor inicial para ambos loops viene dado por las variables de `filaInicio` y `columnaInicio`, mientras que, la condición de terminación está dado por `filaLimite` y `columnaLimite`. El avance para cada bucle depende del valor de avance para filas y columnas, pues si se colocó que no se avanza en cierta dirección, entonces se coloca su valor de avance predeterminado como 1. Este proceso se hace por medio del operador ternario `?`.

Entonces, para verificar que sí se pueda producir una fusión, se revisa que no se esté sobre una casilla nula, así como que el valor de la casilla actual y el valor de la casilla siguiente (dependiendo de la configuración de las variables de avance) sean iguales. Si se cumplen esas dos condiciones, se duplica el valor de la casilla actual y se hace 0 el valor de la casilla siguiente. Posteriormente, se llama la función `actualizarPuntuacion()` para sumar el puntaje producto de la fusión que se realizó. Finalmente, se corre la presente columna a la siguiente para evitar fusiones múltiples con un único movimiento. 

## `gui.c`
- `render_tablero()`

Esta sección contiene la implementación necesaria para mostrar una interfaz gráfica por medio de las bibliotecas **SDL2** y **SDL2_ttf**, mediante la declaración de la función `reader_tablero()`, la cual renderiza gráficos en la ventana del juego. Esta función recibe como argumento un puntero `Game* game`, así como un puntero a `SDL_Renderer* renderer`.

Específicamente, la función se encarga de inicializar las variables necesarias para la ventana: establece el tamaño de las celdas del tablero en píxeles y define el color de fondo. También, se carga la fuente, configura el tamaño a utilizar y establece el color a utilizar para renderizar las celdas.

Primero, carga la puntuación del usuario a la ventana para ser renderizada. Esta se muestra en la parte izquierda de la ventana creada.

Ahora bien, para cargar los datos de casilla del tablero a la ventana, se utiliza un `for` anidado dentro de otro `for`, con el fin de recorrer `game->tablero`, entrada por entrada. Entonces, se renderiza cada elemento `SDL_Rect cell`, al indicar su tamaño en píxeles. Con respecto al color de la celda, dependiendo de su contenido que tenga en la posición del tablero, se le asigna un color en específico.

En cuanto al texto de la celda, de igual manera, dentro del loop, se verifica que la celda en cuestión no esté vacía (en caso de estarlo, no se muestra texto). Luego, se coloca en el centro de la casilla y se renderiza.

Al salir de los loops en cuestión, se liberan los recursos que se accedieron para modificar la ventana y se actualiza esta con la nueva información con la función `SDL_RenderPresent(renderer)`.

## `main.c`
- `main()`

Se inicializa el seed para números aleatorios usando el tiempo actual, por medio de `srand(time(NULL))`. Seguidamente, se declara una variable `direccion`, la estructura de juego `game` y se le pide al usuario una entrada del tamaño del tablero que para que sea valida debe de estar entre 3 y 5, al llamar a la función `checkSize()`. Luego, se inicializa SDL2 para la ejecución de la interfaz `SDL_Init(SDL_INIT_VIDEO)`, se inicializa el manejo de fuentes con `TTF_Init()`, se crea la ventana `SDL_CreateWindow()` la cual recibe como uno de sus argumentos el tamaño del tablero (dependiendo del número de casillas ingresada, este varía) y finalmente se crea el renderer `SDL_Renderer`.

Una vez se crea la ventana y se inicializa el renderer, se llama init_board(&game) para inicializar el tablero de juego, se agregan las dos primeras casillas random para iniciar el juego `addCasillaRandom(&game)` y se establece un bucle `while` principal para verificar que el juego no haya terminado con `checkPerder(&game) == ERROR_NONE` o que el usuario no haya ingresado `q` para salir, pues se revisa `!quit`. El ingreso de la tecla `q` cambia el valor de la variable `quit` a 1.

Posteriormente, se da la gestión de eventos dentro del bucle que se encarga de verificar las entradas del usuario por medio de teclas o de las flechas con `q` para salir `(!quit)`, `u` para mover arriba, `d` para mover abajo, `l` para mover hacia la izquierda y `r` para mover a la derecha. Cualquier otra entrada el sistema la reconoce como inválida y se ignora dentro del loop. Una vez se verifique que sea válida la entrada del usuario, se ejecutan estas funciones dependiendo el caso que aplique `moverCasillas()`, `addCasillaRandom()` y `fusionarCasillas()`. Si el jugador no ha perdido o no ha ingresado `q`, se renderiza el tablero de acuerdo a lo ingresado con `render_board(&game, renderer)`.

Una vez el jugador haya perdido o ingresado `q`, se destruye el renderer y la ventana, se liberan los recursos freeTablero(&game) de la memoria dinámica reservada y se finaliza SDL_ttf con TTF_Quit() y SDL2 con `SDL_Quit()`. Finalmente el programa sale con `exit(EXIT_SUCCESS)` indicando que el programa se ejecutó correctamente.

## Build system: Meson

Meson es un sistema de construcción de código abierto, su función en este proyecto es poder compilar y unir los archivos `main.c`, `movement.c`, `game-logic.c` y `gui.c` con sus respectivos archivos *header* en un solo ejecutable `2048`. En este archivo primero se definen las propiedades generales del proyecto como el nombre, lenguaje y versión. Posteriormente se definen las dependencias del proyecto `sdl2` y `sdl2_ttf`. Esto para que el meson durante la ejecución verificará si estas se encuentran instaladas para poder generar la carpeta `build`, en caso contrario indicará que no se encontró alguna de las dependencias. 

Luego se incluyen los archivos *header* y la fuente que se encuentran en `include`. Seguido de esto se dividen los archivos de fuente que hay en `src` en tres categorías:
- `game_sources`
- `gui_sources`
- `main_source`

Esto para tener una mayor claridad que a que parte del proyecto pertenece cada archivo de fuente, y posteriormente se unen todos los archivos de fuente en una sola línea que contiene todos los archivos `src = game_sources + gui_sources + main_source`. Y por último meson generará el ejecutable `2048`uniendo todas las estructuras previamente definidas. 

Pero para que estas instrucciones puedan ejecutarse correctamente hay que seguir ciertos pasos.


# Resultados
En este apartado se muestran algunos de los resultados obtenidos al momento de la ejecución del programa para demostrar su funcionalidad.

* **Entrada del usuario para escoger el tamaño del tablero**: A continuación se muestra el momento en el que se le pide al usuario ingresar el tamaño del tablero tanto cuando ingresa opciones válidas como opciones no validas.
<img src="https://github.com/DanielSaenz11/IE0117-2048-game/blob/main/images/validacion de entrada.jpeg" alt="Logo" width="420" height="195">

* **Tablero 3x3**: En esta sección  se muestra el tablero de 3 casillas por 3 casillas.
<img src="https://github.com/DanielSaenz11/IE0117-2048-game/blob/main/images/tablero3x3.png" alt="Logo" width="200" height="200">

* **Tablero 4x4**: En esta sección  se muestra el tablero de 4 casillas por 4 casillas.
<img src="https://github.com/DanielSaenz11/IE0117-2048-game/blob/main/images/tablero4x4.png" alt="Logo" width="200" height="200">

* **Tablero 5x5**: En esta sección se muestra el tablero de 5 casillas por 5 casillas.
<img src="https://github.com/DanielSaenz11/IE0117-2048-game/blob/main/images/tablero5x5.jpeg" alt="Logo" width="200" height="200">

* **Condición de pérdida**: En la siguiente figura, el programa notifica al usuario cuando ocurre la condición de perdida de la partida. Además se le muestra al usuario los puntos obtenidos al terminar el juego.
<img src="https://github.com/DanielSaenz11/IE0117-2048-game/blob/main/images/condiciondeperdida.png" alt="Logo" width="420" height="135">

* **Abandono de partida**: durante cualquier momento de la ejecución del juego, el usuario puede abandonar/quitar la partida. La siguiente imagen representa el texto donde se transmite la condición previamente explicada.
<img src="https://github.com/DanielSaenz11/IE0117-2048-game/blob/main/images/condicion de salida.png" alt="Logo" width="420" height="135">

Además, se utilizó `valgrind` para analizar si hay memory leaks dentro del programa y si la memoria reservada del heap se está liberando correctamente para el tablero. Después de una breve investigación, se determinó que es normal que al utilizar programas para interfaces gráficas como SDL2, no se libere toda la memoria; es decir, que quede memoria en condición de **still reachable**, la cual es utilizada por la computadora al finalizar la ejecución del programa. Es una situación usual entre los usuarios de SDL2, mientras no aumente el número de memoria **still reachable** (se cumple la condición en el caso del proyecto), por lo que, no hay preocupación mayor con esta situación.

## Conclusiones

El desarrollo del juego 2048 en C con SDL2 se concluye como relativamente exitoso. Este incluye una lógica sólida para los movimientos y combinaciones de casillas, condiciones claras de victoria y derrota, y una interfaz gráfica interactiva que mejora la experiencia del usuario mediante la implementación de librerías específicas. Si bien es cierto, hubieron alcances que no se realizaron, como la implementación del transcurso del tiempo en la ventana de SDL2, las animaciones para el movimiento y fusión de las casillas y el rastreo de la máxima puntuación registrada; el balance es positivo, pues se cumplieron los 3 objetivos específicos del proyecto, como se mencionó.

En cuanto a las posibles mejoras del proyecto, se tiene que se podría implementar el ingreso del tamaño del tablero y las instrucciones dentro de la interfaz gráfica; es decir, que se muestre una ventana para solicitar los datos del usuario y luego otra para jugar. De igual manera, se podría mejorar el aspecto de la interfaz gráfica con animaciones sutiles para el movimiento, fusión y aparición de casillas en el tablero. Finalmente, se podría mostrar un mensaje dentro de la ventana al perder o ganar. 

# Referencias bibliográficas
1. Meson Development Team, s.f. [Online]. Available: https://mesonbuild.com/Quick-guide.html
2. S. Mitchell, SDL Game Development. Packt Publishing, abril 2013. [Online]. Available: https://play.google.com/store/books/details?id=SbmfrHIlhK4C&source=gbs_api
3. SDL Library Documentation. https://documentation.help/SDL/index.html
4. GeeksForGeeks. SDL library in C/C++ with examples. https://www.geeksforgeeks.org/sdl-library-in-c-c-with-examples/


<p align="right">(<a href="##proyecto-de-final-de-curso---programación-bajo-plataformas-abiertas-ie-0117">Volver al inicio</a>)</p>