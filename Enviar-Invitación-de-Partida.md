| ENVIAR INVITACIÓN A PARTIDA |                                                              |
| --------------------------- | ------------------------------------------------------------ |
| Id                          | 10                                                           |
| Autor                       | José Manuel Pérez Verdejo                                    |
| Fecha de creación           | 01 de Septiembre del 2018                                    |
| Fecha de actualización      | 06 de Septiembre del 2018                                    |
| Actor                       | Jugador                                                      |
| Descripción                 | El Jugador que creó la partida actual envía una invitación a jugar |
| Precondiciones              | El jugador tiene una cuenta creada<br />El jugador creó una partida |
| Flujo Normal                | 1.  El sistema muestra un mensaje con las opciones de invitación a Usuario registrado o Invitado<br />2. El Jugador selecciona "Invitar Usuario". Si selecciona "Invitar Usuario no Registrado (ver FA 1)"<br />3. El sistema solicita el nombre de usuario<br />4. El Jugador ingresa el nombre de usuario<br />5. El sistema valida el nombre ingresado con la Base de Datos (ver EX 1)(ver FA 2)<br />6. El sistema genera un código único de la partida  y envía un correo con él (ver EX 2)<br />7. El sistema muestra un mensaje "Se ha envíado el correo de invitación al usuario"<br />8. Fin del CU |
| Flujos Alternos             | **FA 1 - El Usuario selecciona "Invitar Usuario No Registrado"**<br />1. El sistema solicita el correo electrónicode usuario<br />2. El Jugador ingresa el correo electrónicode usuario<br />3. El sistema genera un código único de la partida  y envía un correo con él (ver EX 2)<br />4. El sistema muestra un mensaje "Se ha envíado el correo de invitación al usuario"<br />5. Fin del CU<br />**FA 2 - El nombre de Usuario ingresado no existe en la Base de Datos**<br />1. El sistema muestra el mensaje "No hay Usuarios registrados con ese nombre"<br />2. Regresa al paso 3 del Flujo Normal |
| Excepciones                 | **EX 1 - Error de conexión con la BD**<br />1. El sistema muestra mensaje: "Error de conexión con la Base de Datos"<br /><br />2. Fin del CU<br />**EX 2 - Error al enviar código**<br />1. El sistema muestra mensaje "Tenemos problemas para enviarte tu código, intenta nuevamente"<br />2. Fin del CU |
| Postcondiciones             | El sistema envía un correo con el código de invitación a la partida |
| Include                     |                                                              |
| Extends                     |                                                              |