| VER LEADERBOARD        |                                                              |
| ---------------------- | ------------------------------------------------------------ |
| Id                     | 4                                                            |
| Autor                  | Daniela Hernández Valenzuela                                 |
| Fecha de creación      | 06 de Septiembre del 2018                                    |
| Fecha de actualización |                                                              |
| Actor                  | Jugador                                                      |
| Descripción            | Permite ver el leaderboard                                   |
| Precondiciones         | Hay más de un jugador registrado                             |
| Flujo Normal           | 1.  El sistema recopila los correos electronicos de los jugadores (EX 1)<br />2. El sistema ordena y muestra a los jugadores por numero de partidas ganadas (FA 1)<br />3. Fin de CU |
| Flujos Alternos        | **FA 1 - Boton ordenar por partidas jugadas**<br />1. El jugador presiona el botón "ordenar por partidas jugadas"<br />2. El sistema ordena y muestra a los jugadores por numero de partidas jugadas<br />3. Fin del CU |
| Excepciones            | **EX 1 - Error de conexión con la BD**<br />1. El sistema muestra mensaje: "Error de conexión con la Base de Datos"<br />2. Fin del CU |
| Postcondiciones        | El sistema muestra el leaderboard ordenado                   |
| Include                |                                                              |
| Extends                |                                                              |