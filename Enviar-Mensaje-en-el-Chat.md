| ENVIAR MENSAJE EN EL CHAT |                                                              |
| ------------------------- | ------------------------------------------------------------ |
| Id                        | 11                                                           |
| Autor                     | José Manuel Pérez Verdejo                                    |
| Fecha de creación         | 01 de Septiembre del 2018                                    |
| Fecha de actualización    | 06 de Septiembre del 2018                                    |
| Actor                     | Jugador                                                      |
| Descripción               | Un Jugador envía un mensaje visible para todos los Jugadores en la partids |
| Precondiciones            | El jugador tiene una cuenta creada<br />Hay Jugadores en la partida |
| Flujo Normal              | 1.  El Jugador ingresa el mensaje deseado y da click en "Enviar"<br />2. El sistema envía el mensaje a los miembros de la partida (ver FA 1 Error con al conexión a la red)<br />3. El sistema muestra el mensaje recibido en los chat laterales de los jugadores<br />4. Fin del CU |
| Flujos Alternos           |                                                              |
| Excepciones               | **EX 1 - Error de conexión con la red**<br />1. El sistema muestra mensaje: "Tenemos problemas para enviár tu mensaje"<br /><br />2. Fin del CU<br /> |
| Postcondiciones           | El sistema envía el mensaje y lo muestra a los demás jugadores |
| Include                   |                                                              |
| Extends                   |                                                              |