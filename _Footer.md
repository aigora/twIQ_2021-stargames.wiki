

![](https://github.com/aigora/twIQ_2021-stargames/blob/master/images/logo2.png)

Este proyecto se basa en varios juegos que te harán pasar un buen rato, en este caso hemos seleccionado dos de los juegos mas míticos ,como son: el ahorcado y el snake.
#OBJETIVOS
1. El principal objetivo de nuestro proyecto es que la gente disfrute jugando , para ello puedo seleccionar al juego que más le guste. Donde podrá competir solo o contra alguien.
2. Otro objetivo a destacar es el aprendizaje y la competitividad que producen estos juegos.
# DIAGRAMA DE FLUJO
Este diagrama representa el funcionamiento del programa

![](https://github.com/aigora/twIQ_2021-stargames/blob/master/images/Diagramadeflujo2.png)

# FUNCIONES DEL PROGRAMA
>MENU

El menú dará la bienvenida al usuario y con ello elegirá su juego. El menú constará de tres opciones:

1.Si pulsa 1 -> Abrirá el Snake.

2.Si pulsa 2 -> Abrirá el Ahorcado.

3.Si pulsa 3 -> El programa se despedirá finalizará.

![](https://github.com/aigora/twIQ_2021-stargames/blob/master/images/imagen1.png)

> ELECCION DEL JUEGO

Si el usuario elige el Snake podrá seleccionar entre ver las reglas del juego e iniciar el juego.

![](https://github.com/aigora/twIQ_2021-stargames/blob/master/images/imagen5.png)

Si el usuario pulsa R ,se mostraran las reglas del juego.

![](https://github.com/aigora/twIQ_2021-stargames/blob/master/images/image12.png)

Si el usuario pulsa I, se iniciara el juego.

![](https://github.com/aigora/twIQ_2021-stargames/blob/master/images/imagen3.png)

Si el usuario elige el ahorcado podrá seleccionar entre ver las reglas del juego e iniciar el juego.

![](https://github.com/aigora/twIQ_2021-stargames/blob/master/images/imagen5.png)

Si el usuario pulsa R ,se mostraran las reglas del juego.

![](https://github.com/aigora/twIQ_2021-stargames/blob/master/images/imagen8.png)

Si el usuario pulsa I, se iniciara el juego.

![](https://github.com/aigora/twIQ_2021-stargames/blob/master/images/imagen9.png)


# SNAKE

Si el jugador bate el récord aparecerá un mensaje de : FELICIDADES HAS BATIDO EL RECORD

![](https://github.com/aigora/twIQ_2021-stargames/blob/master/images/imagen4.png)

# AHORCADO

Si el jugador acierta la palabra aparecerá un mensaje de: ENHORABUENA,HAS GANADO.

![](https://github.com/aigora/twIQ_2021-stargames/blob/master/images/imagen10.png)

Si el jugador pierda todas las oportunidades y no consigue adivinar la palabra aparecerá un mensaje de : HAS PERDIDO.

![](https://github.com/aigora/twIQ_2021-stargames/blob/master/images/imagen11.png)


# FUNCIONES DEL JUEGO SNAKE

> `void gotoxy(int x, int y)`

Esta funcion sirve para crear la zona del juego.

> `void color(int b)`

Se utiliza para señalar de distinto color el mapa.

> `int Block(char head[2])`

Crea las zonas limitantes del mapa.

> `int Eat(char snake[2])`

Funciona de tal forma que aparezca otra manzana cuando la serpiente se ha comido una y señala la puntuación de una manzana.

> `void Draw(char **snake, int len)`

Define el color, coordenada y símbolo de la manzana y la cabeza y fila de la serpiente.

> `char** Move(char **snake, char dirx, int *len)`

Sirve para elegir la dirección de la serpiente, la longitud y velocidad de la serpiente.
 
También modifica la puntuación.

> `void init(char plate[N+2][N+2], char ***snake_x, int *len)`

Define la longitud principal de la serpiente y que solo pueda moverse una coordenada.

Crea el mapa adquiriéndole un símbolo a la pared. A demás, se le añade un símbolo al cuerpo de la serpiente.

> `void Manual()`  

Señala donde se indica la ayuda de cómo jugar y la puntuación adquirida en el momento.

> `int File_in() `

Crea un fichero que guarda la puntuación máxima o récord.

> `int File_out() `

Guarda la puntuación y señala cuándo has superado el récord y lo cambia, también señala que has perdido.

> `void Free(char **snake, int len)`

Sirve para que el juego reinicie los datos de la puntuación y de la longitud y velocidad de la serpiente una vez terminado.

# LIBRERÍAS UTILIZADAS

<windows.h>: 

Sirve para situar el mapa en las coordenadas que se desee y el color de él.


<stdlib.h>: 

Se utiliza `rand` para que aparezca una nueva manzana cuando la serpiente se ha comido una.

Se utiliza `free` para liberar el espacio.

Se utiliza `exit` para terminar el programa.

<time.h>:

Se utiliza para que la velocidad de la serpiente se modifique cuando come una manzana.

<stdio.h>

Es el archivo de cabecera que contiene las definiciones de las constantes, las declaraciones de funciones de la biblioteca estándar del lenguaje de programación C para hacer operaciones, estándar, de entrada y salida, así como la definición de tipos necesarias para dichas operaciones.

<string.h>:

En el ahorcado se utiliza para saber si has acertado una o varias letras de la palabra,si has fallado o repetido una letra. También paradictaminar si has acertado la palabra o has perdido.

En el snake se usa para la longitud de la serpiente.

<conio.h>

Se utiliza `gotoxy` para controlar el color del fondo y las coordenadas de la manzana.

# LIBRERÍA TCS.H

Utilizamos `#ifndef SQLISH_H` y `#define SQLISH_H` para iniciar la librería, guardando todas las funciones y librerías explicadas anteriormente.

Es necesaria para que el programa funcione. 











 




