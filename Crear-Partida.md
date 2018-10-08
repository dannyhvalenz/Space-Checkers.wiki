| CREAR PARTIDA          |                                                              |
| ---------------------- | ------------------------------------------------------------ |
| ID                     | 5                                                            |
| Autor                  | Daniel Escamilla Cortés                                      |
| Fecha de creación      | 6 de Septiembre del 2018                                     |
| Fecha de actualización | 6 de Septiembre del 2018                                     |
| Actor                  | Jugador                                                      |
| Descripción            | El Jugador selecciona una pieza y realiza un movimiento dentro del tablero en su turno |
| Precondiciones         | - El Jugador tiene su sesión iniciada<br />- El Jugador esta en el menu principal |
| Flujo Normal           | 1. El Jugador da click en el botón "Crear partida"<br/>2. El Sistema muestra la ventana de "Configuración de partida"<br/>3. El Jugador configura las opciones de la PARTIDA<br/>    3.1 El Jugador da click en el boton para encender o apagar la predicción de movimiento para la partida<br/>    3.2 El Jugador selecciona si quiere permitir solo jugadores registrados o permitir invitados<br/>4. El Jugador da click en "Crear partida" (FA1)<br/>5. El Sistema comprueba las configuraciones y crea la PARTIDA(EX1)<br/>6 . Fin de CU |
| Flujo Alterno          | **FA 1. El Jugador da click en "Cancelar"**<br/>    1.1 El Sistema regresa al menu principal<br/>    1.2 Fin de CU |
| Excepción              | **EX 1. Error en la creación de la partida**<br/>   1.1 El Sistema manda un mensaje "Error al crear la partida. Intente denuevo"<br/>   1.2 Fin de CU |
| Postcondiciones        | - El Sistema crea la partida con las configuraciones puestas por el Jugador |