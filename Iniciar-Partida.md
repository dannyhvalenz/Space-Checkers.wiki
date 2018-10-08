| INICIAR PARTIDA        |                                                              |
| ---------------------- | ------------------------------------------------------------ |
| ID                     | 6                                                            |
| Autor                  | Daniel Escamilla Cortés                                      |
| Fecha de creación      | 6 de Septiembre del 2018                                     |
| Fecha de actualización | 6 de Septiembre del 2018                                     |
| Actor                  | Jugador                                                      |
| Descripción            | El Jugador inicia la partida cuando todos los jugadores esten listos |
| Precondiciones         | - El Jugador esta con la sesión iniciada<br/>- El Jugador esta dentro de la partida creada por el |
| Flujo Normal           | 1. Los Jugador eligen su color para la partida<br/>2. El Sistema aparta el color elegido y bloquea el color para los otros jugadores<br/>3. El Jugador dueño da click en "Iniciar"(FA1)<br/>4. El Sistema carga el tablero de juego con las piezas respectivas a los Jugador unidos(EX1)<br/>5. Fin de CU |
| Flujo Alterno          | **FA 1. La partida tiene uno o cinco jugadores unidos**<br/>    1.1 El Sistema deshabilita el boton de "Iniciar"<br/>    1.2 Si se une un Jugador nuevo o se sale un Jugador<br/>          1.2.1 El Sistema habilita el boton de "Iniciar"<br/>          1.2.2  Regresa al punto 1 del Flujo Normal |
| Excepción              | **EX 1. Error al iniciar la partida**<br/>    1.1 El Sistema manda mensaje "Error al iniciar la partida. Intente denuevo" |
| Postcondiciones        | - El Sistema asigna los colores elegidos por lo Jugadores<br/>- El Sistema inicia el tablero con las piezas de los colores elegidos por los Jugadores |