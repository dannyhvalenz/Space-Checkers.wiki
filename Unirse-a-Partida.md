| UNIRSE A  PARTIDA      |                                                              |
| ---------------------- | ------------------------------------------------------------ |
| Id                     | 3                                                            |
| Autor                  | Daniela Hernández Valenzuela                                 |
| Fecha de creación      | 06 de Septiembre del 2018                                    |
| Fecha de actualización |                                                              |
| Actor                  | Jugador                                                      |
| Descripción            | Permite al usuario iniciar sesión                            |
| Precondiciones         | El jugador tiene una cuenta creada                           |
| Flujo Normal           | 1.  El sistema solicita código de la partida a la que invitaron al jugador<br />2. El jugador ingresa el código<br />3. El jugador presiona el botón "Unirse"<br />4. El sistema valida el código (FA. 1) (EX. 1)<br />5. El sistema muestra el lobby de la partida<br />6. Fin del CU |
| Flujos Alternos        | **FA 1 - Código inválido o expirado**<br />1. El sistema muestra mensaje: "Código inválido o expirado"<br />2. El sistema vacia el campo<br />3. Regresa al paso 2 del Flujo Normal |
| Excepciones            | **EX 1 - Error de conexión con la BD**<br />1. El sistema muestra mensaje: "Error de conexión con la Base de Datos"<br /><br />2. Fin del CU |
| Postcondiciones        | El jugador se une a la partida                               |
| Include                |                                                              |
| Extends                |                                                              |