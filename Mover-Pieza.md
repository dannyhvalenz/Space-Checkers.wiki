| MOVER PIEZA            |                                                              |
| ---------------------- | ------------------------------------------------------------ |
| ID                     | 7                                                            |
| Autor                  | Daniel Escamilla Cortés                                      |
| Fecha de creación      | 6 de Septiembre del 2018                                     |
| Fecha de actualización | 6 de Septiembre del 2018                                     |
| Actor                  | Jugador                                                      |
| Descripción            | El Jugador mueve una pieza a un lugar valido                 |
| Precondiciones         | - La partida esta iniciada<br/>- Es el turno del Jugador     |
| Flujo Normal           | 1. El Jugador selecciona una pieza para mover(FA1)<br/>2. El Jugador selecciona un lugar de tablero a donde mover la ficha(FA2)<br/>3. El Sistema mueve la pieza al lugar seleccionado<br/>4. El Sistema actualiza el tablero para todos los Jugadores (EX1)<br/>5. El Sistema termina el turno del Jugador<br/>6. Fin de CU |
| Flujo Alterno          | **FA 1. El Jugador tiene activado la prediccion de movimiento**<br/>    1.1 El Sistema ilumina las casillas a donde es posible hacer un movimiento valido<br/>     1.2 Regresa al punto 2 del Flujo Normal<br/>**FA 2. La casilla seleccionada no es un movimiento válido**<br/>     2.1 El Sistema manda un mensaje "Movimiento no válido"<br/>     2.2 Regresa al punto 1 del Flujo Normal |
| Excepción              | **EX 1. Error en la conexion con los otros jugadores**<br/>    1.1 El Sistema regresa la pieza movida a su lugar original<br/>    1.2 El Sistema manda un mensaje "Error en la conexion. Intente denuevo" |
| Postcondiciones        | - El Sistema mueve la pieza al nuevo lugar seleccionado por el Jugador<br/>- El Sistema actualiza el tablero para todos los jugadores de la partida |