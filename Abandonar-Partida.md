| ABANDONAR PARTIDA      |                                                              |
| ---------------------- | ------------------------------------------------------------ |
| ID                     | 8                                                            |
| Autor                  | Daniel Escamilla Cortés                                      |
| Fecha de creación      | 6 de Septiembre del 2018                                     |
| Fecha de actualización | 6 de Septiembre del 2018                                     |
| Actor                  | Jugador                                                      |
| Descripción            | El Jugador abandona la Partida en curso                      |
| Precondiciones         | - El Jugador esta en una Partida                             |
| Flujo Normal           | 1. El Jugador da click en el boton "Abandonar partida"<br/>2. El Sistema manda un mensaje "¿Estas seguro de abandonar la partida? Esta no contara para tu puntacion de partidas jugadas"<br/>3. El Jugador da click en el boton "SI" (FA1)<br/>4. El Sistema desconecta al Jugador de la partida<br/>5. El Sistema limpia las piezas del Jugador que abandono la partida<br/>6. El Sistema actualiza el tablero de los otros Jugador (EX1)<br/>7. Fin de CU |
| Flujo Alterno          | **FA 1 - El Jugador da click en el boton "No"**<br/>     1.1 El Sistema cierra el dialogo y muestra el tablero<br/>     1.2 Fin de CU |
| Excepción              | **EX 1 - Error al actualizar el tablero**<br/>    1.1 El Sistema manda un mensaje "Error al actualizar el tablero. Intentando de nuevo..."<br />    1.2 Regresa al paso 6 del Flujo Normal |
| Postcondiciones        | - El Sistema desconecta al Jugador de la partida<br/>- El Sistema limpia y actualiza el tablero a los demas jugadores |