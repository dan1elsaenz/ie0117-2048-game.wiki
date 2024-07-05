<!-- PROJECT LOGO -->
<br />
<div align="center">
  <a href="https://github.com/DanielSaenz11/IE0117-2048-game">
    <img src="https://github.com/DanielSaenz11/IE0117-2048-game/blob/main/2048.png" alt="Logo" width="80" height="80">
  </a>

<h3 align="center">Proyecto de final de curso - Programación bajo plataformas abiertas IE-0117</h3>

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


<!-- TABLA DE CONTENIDOS -->
<details>
  <summary>Tabla de contenidos</summary>
  <ol>
    <li>
      <a href="#about-the-project">Acerca del Proyecto</a>
      <ul>
        <li><a href="#built-with">Objetivos</a></li>
        <li><a href="#built-with">Alcances</a></li>
        <li><a href="#built-with">Librerías Implementadas</a></li>
      </ul>
    </li>
    <li>
      <a href="#getting-started">Implementación</a>
      <ul>
        <li><a href="#prerequisites">game-logic.c</a></li>
        <li><a href="#installation">movement.c</a></li>
        <li><a href="#prerequisites">gui.c</a></li>
        <li><a href="#installation">main.c</a></li>
      </ul>
    </li>
    <li><a href="#usage">Resultados de ejecución</a></li>
    <li><a href="#roadmap">Conclusiones</a></li>
    <li><a href="#contributing">Referencias</a></li>
  </ol>
</details>

<!-- ABOUT THE PROJECT -->
## Acerca del proyecto
El presente proyecto del curso IE0117 - Programación bajo Plataformas Abiertas de la Universidad de Costa Rica consiste en la implementación del juego 2048 en lenguaje de programación C. Para el desarrollo del programa, fue necesario la creación de 4 archivos en el lenguaje C, divididos por funcionalidad, así como 3 archivos headers que contienen la declaración de las funciones y *data types* empleados. Los archivos de código se describen a continuación:

* `main.c`: Coordina la inicialización de recursos gráficos, la lógica del juego y la interacción con el usuario a través de **SDL** y **SDL_ttf**. 

* `movement.c`: Contiene las funciones específicas para manejar el movimiento y la fusión de las casillas propias del juego 2048.

* `game-logic`: Contiene las funciones esenciales para gestionar la lógica del juego 2048, incluyendo la inicialización del tablero, la generación de nuevas casillas y la verificación del estado del juego (ganar o perder).

* `gui.c`: Contiene las funciones necesarias para el manejo de la interfaz grafica del juego 2048 mediante el uso de la librería **SDL2**.

* gui.h: Archivo de encabezado personalizado para las funciones de la interfaz gráfica de usuario.
* game-logic.h: Archivo de encabezado personalizado para las funciones de lógica del juego.
* movement.h: Archivo de encabezado personalizado para las funciones de movimiento del juego.

### Objetivo general

Crear un programa interactivo del juego 2048 en el lenguaje de programación C, por medio del uso de la biblioteca open source SDL2 para la interfaz gráfica del proyecto.**

### Objetivos específicos

1. **Lógica de programación del juego 2048**
    - Condiciones de victoria/derrota
    - Movimientos
    - Combinación de casillas
2. **Interfaz gráfica con la biblioteca SDL2**
3. **Documentación detallada del proyecto en GitHub**
    - Instalación de bibliotecas
    - Compilación
    - Ejecución

## Alcances

1. **Interfaz gráfica simple**
    - Animaciones sencillas de unión de casillas
    - Puntuación y puntuación máxima arriba del tablero
    - Tiempo jugado
2. **Plataforma: Linux**
3. **Tablero**
    - 3-5 casillas por lado
4. **Input del usuario**
    - Flechas del teclado

## Bibliotecas a utilizar:

### Bibliotecas estandar de C
1. `time.h`
    - Tiempo transcurrido y posición de nuevas casillas.

### Bibliotecas de SDL
1. `SDL2/SDL.h` 
    - Para todas las funciones y tipos de datos de SDL2 que proporcionan una capa de abstracción para gráficos, sonido y entrada.
2. `SDL2/SDL_ttf.h`
    - Para el soporte de fuentes TrueType en SDL2.

### Archivos de cabecera personalizados:
1. `gui.h`
2. `game-logic.h`
3. `movement.h`

# Implementacion
## game-logic.
...

## movement.c
...

## gui.c
En esta tercera implementacion como se menciono previamente contiene la implementacion necesaria para implementar una interfaz grafica por medio de las bibliotecas SDL2 y SDL2_ttf mediante la declaracion de funciones undamentales para interactuar con el usuario, renderizar gráficos en la ventana del juego y manejar eventos de entrada.

Contiene unicamente una funcion llamada render_board la cual se encarga de renderizar el tablero. El modo de operacion de esta funcion es el siguiente:
- Inicializa las variables, establece el tamano de las celdas en pixeles, define el color de fondo.
- Carga la fuente, configura el tamano a utilizar y establece el color a utilizar para redenrizar las celdas.

Crea un ciclo for que realiza lo siguiente:
- Renderiza el tablero.
- Renderiza cada celda.
- Renderiza el el texto de las celdas.
- Limpia los recursos.

- Fuera del ciclo libera la fuente despues de su uso y llama a la funcion de **render_board** para actualizar los cambios en la ventana . 

## main.c
Con respecto a la 


<p align="right">(<a href="#readme-top">Volver al inicio</a>)</p>