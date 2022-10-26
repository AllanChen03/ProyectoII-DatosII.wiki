**Documentacion Proyecto II Algoritmos y Estructuras de Datos II**

**Li Hao Allan Chen Liang-2019049482** /
**Allan Ruben Prieto Badilla-2021032988**

***

**Introducción**

Para el presente proyecto, se desarrolla un juego llamado "checkers" o damas, programado en el lenguaje de C++. El principal objetivo del proyecto es poner en practica lo aprendido en el curso para desarrollar un juego, utilizando el algoritmo backtraking para que el rival se maneje con IA(Inteligencia Artificial) e intente ganarnos. Ademas, construir un control programado en arduino, para que el usuario pueda controlar las fichas.  

Se crea una GUI(Interfaz Grafica) con la biblioteca grafica Qt version 5, en donde el usuario puede ver el tablero del juego y las damas. El tablero es una matriz que tiene un tamano de 8x8 y el usuario puede ver los numeros de las filas y las columnas para saber a que casilla se puede mover. Las fichas del jugador son de color negro y las del rival de color rojo. 

Las reglas del juego son las reglas clasicas de las damas, cada jugador dispone de 12 fichas, las fichas se pueden mover una casilla en diagonal siempre para adelante y puede comer al tener una ficha rival en una casilla vecina diagonal. No se permite comer doble y tampoco es obligado comer. Al llegar una ficha al otro lado del tablero, la ficha pasa a ser una reina y puede moverse para arriba o para abajo siempre y cuando sea en diagonal. El juego finaliza cuando un jugador se queda sin fichas.

El juego se puede controlar con el teclado de la computadora o con un control keypad programado en arduino. Para construir el control se utilizaron keypads, jumpers, leds, arduino uno y una protoboard. El keypad tiene un tamano de 4x3 y tiene los siguientes valores: {1,2,3,4,5,6,7,8,9,*,0,#} que permiten al usuario elegir primero la fila a la que se quiere mover y luego la columna, con el boton "*" el jugador puede atacar y comerse una ficha del rival, al atacar se enciende una led de color azul que parpadea 10 veces. Si el rival le come una ficha al usuario entonces se enciende una led de color rojo que parpadea 10 veces.

Para la inteligencia artificial del rival, se utiliza el algoritmo de backtraking, el cual va a buscar todas las combinaciones de movimientos posibles hasta encontrar y seleccionar el mejor movimiento, el algortimo va a verificar los movimientos disponibles y tendra de prioridad los movimientos en donde puede salvar una ficha o comer una ficha del usuario. 


***


**Diagrama de clases**


***


**Conclusiones**

***

**Referencias**

