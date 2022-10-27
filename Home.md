**Documentación Proyecto II Algoritmos y Estructuras de Datos II**

**Checkers**

**Li Hao Allan Chen Liang-2019049482** /
**Allan Ruben Prieto Badilla-2021032988**

**Profesor: Leonardo Araya Martinez**

***

**Introducción**

Para el presente proyecto, se desarrolla un juego llamado "checkers" o damas, programado en el lenguaje de C++. El principal objetivo del proyecto es poner en práctica lo aprendido en el curso para desarrollar un juego, utilizando el algoritmo backtracking para que el rival se controle con IA (Inteligencia Artificial) e intente ganarnos. además, construir un control programado en Arduino, para que el usuario pueda controlar las fichas.

El proyecto es programado en el sistema operativo Linux, con la distribución de Ubuntu. Para una mejor organización se utiliza el controlador de versiones para gestionar proyectos Azure DevOps, en donde dividimos el proyecto en tareas más pequeñas y tener un mejor control de errores a la hora de desarrollar el proyecto. También utilizamos el controlador de versiones Github, para trabajar en un espacio mas ordenado y tener un respaldo del código.

Se crea una GUI (Interfaz Gráfica) con la biblioteca grafica Qt versión 5, en donde el usuario puede ver el tablero del juego y las damas. El tablero es una matriz que tiene un tamaño de 8x8 y el usuario puede ver los números de las filas y las columnas para saber a qué casilla se puede mover. Las fichas del jugador son de color negro y las del rival de color rojo.

Las reglas del juego son las reglas clásicas de las damas, cada jugador dispone de 12 fichas, las fichas se pueden mover una casilla en diagonal siempre para adelante y puede comer al tener una ficha rival en una casilla vecina diagonal. No se permite comer doble y tampoco es obligado comer. Al llegar una ficha al otro lado del tablero, la ficha pasa a ser una reina y puede moverse para arriba o para abajo siempre y cuando sea en diagonal. El juego finaliza cuando un jugador se queda sin fichas.

El juego se puede controlar con el teclado de la computadora o con un control keypad programado en Arduino. Para construir el control se utilizaron keypad, jumpers, leds, Arduino uno y una protoboard. El keypad tiene un tamaño de 4x3 y tiene los siguientes valores: {1,2,3,4,5,6,7,8,9,0,#} que permiten al usuario elegir primero la fila a la que se quiere mover y luego la columna, con el botón "*" el jugador puede atacar y comerse una ficha del rival, al atacar se enciende una led de color azul que parpadea 10 veces. Si el rival le come una ficha al usuario entonces se enciende un led de color rojo que parpadea 10 veces.

Para la inteligencia artificial del rival, se utiliza el algoritmo de backtracking, el cual va a buscar todas las combinaciones de movimientos posibles hasta encontrar y seleccionar el mejor movimiento, el algoritmo va a verificar los movimientos disponibles y tendrá de prioridad los movimientos en donde puede salvar una ficha o comer una ficha del usuario.

La conexión entre el control y programa se crea con una librería llamada serialport, que nos permite escribir información y enviarla al Arduino para el funcionamiento del control, se necesita esta librería porque las instrucciones del control están en un archivo .ino y el juego esta programado en un archivo .cpp.

***


**Diagrama de clases**

![](https://github.com/AllanChen03/ProyectoII-DatosII/blob/main/Imagenes%20Proyecto/Diagrama.png)

***

**Azure DevOps**

![](https://github.com/AllanChen03/ProyectoII-DatosII/blob/main/Imagenes%20Proyecto/Azure.png)

***

**Referencias**

Shojaei, A. M. (2021, 19 junio). Interfacing 4×3 Membrane Matrix Keypad with Arduino. Electropeak. https://electropeak.com/learn/interfacing-4x3-membrane-matrix-keypad-with-arduino/

Encender un LED con Arduino. (2021, 8 junio). Luis Llamas. https://www.luisllamas.es/encender-un-led-con-arduino/

GeeksforGeeks. (2022, 14 septiembre). Introduction to Backtracking - Data Structure and Algorithm Tutorials. https://www.geeksforgeeks.org/introduction-to-backtracking-data-structure-and-algorithm-tutorials/

Qt Wiki. (s. f.). https://wiki.qt.io/Main

Comunicación serial Arduino - Qt (Parte 1 - Escritura desde Qt). (2019, 20 noviembre). [Vídeo]. YouTube. https://www.youtube.com/watch?v=PpkPZjEDgUw

Ficha negra. (s. f.). pixelsquid. https://www.pixelsquid.com/png/checkers-piece-black-2278386872772203948?image=B06

Ficha roja. (s. f.). pixelsquid. https://www.pixelsquid.com/png/checkers-piece-red-2537930667719661123?image=B02

***