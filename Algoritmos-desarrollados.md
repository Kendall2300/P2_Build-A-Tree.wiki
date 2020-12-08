![Trabajando](https://monitosexperiences.files.wordpress.com/2017/02/enconstruccion21.gif)
## Ventana de Inicio 
La aplicación consta de una ventana principal, en la cual aparecen varios botones que guiarán y ejecutarán diferentes acciones al presionarlos.
El primer botón que aparece es el de _"play"_, al presionarlo abre otra ventana donde se elige si se crea el servidor o se une a un servidor ya creado, para unirse a un servidor ya creado es necesario escribir la dirección IP del servidor para ingresar; antes de poder unirse o crear un servidor para jugar es necesario **escribir un apodo o nickname en el cuadro de texto correspondiente**.
Si se oprime el botón de _"History"_ o historial se abre otra ventana la cual muestra el historial de partidas y su puntaje, ordenado de acuerdo a su nickname, este historial se almacena en un **archivo adicional** al código el cual se lee en la función _"Score"_ en el código.

El siguiente botón que aparece en la ventana inicial del juego es el de _"Help"_ o ayuda, al presionarlo se abre otra ventana en la cual se muestran dos nuevos botones, uno que tiene por nombre _"Controles"_ y otro llamado _"Objetivo"_, el primero al presionarlo nos abre una ventana en la cual se podrán cambiar las teclas utilizadas para jugar, con esto se puede adaptar al gusto del jugador, se toca la tecla en el cuadro de texto correspondiente al movimiento que quiera cambiar de tecla, ya sea salto, moverse a la izquerda, a la derecha etc, luego de eso se presiona el botón de _"Save Changes"_; el botón de objetivo muestra otra pantalla, la cual muestra las especificaciones del juego, una pequeña descripción de cómo se juega, este texto se almacena en un **archivo adicional**.

El botón _"Credits"_ al presionarlo muestra toda la información de dónde se creó el juego, el o los lenguajes de programación utilizados, los programadores, versión del programa y los módulos utilizados.
Para finalizar el botón de _"Exit"_ funciona para la finalización del juego, a la hora de presionarlo aparecerá una pequeña ventana emergente preguntando si en realidad desea salir del juego, con dos botones de ok y cancelar.

## Builder
Para la creación y facilitar el desarrollo se decidio implementar builder que nos permite desarrollar objetos comlejos por medio de la utilización de vario constructores. En este caso se utilizan para poder crear los controles de los diferentes jugadores.

## Server
El servidor por medio de sockets manda mensajes hacia el cliente, los cuales hacen que los challenges sean escogidos aleatoriamente, además de eso recibe mensajes para mantener el control de cuales jugadores han tomado un token, el control de los árboles de los jugadores y el tiempo de la partida; el servidor es simple y está hecho en JAVA.