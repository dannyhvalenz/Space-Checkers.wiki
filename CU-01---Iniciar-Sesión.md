| INICIAR SESION         |                                                              |
| ---------------------- | ------------------------------------------------------------ |
| Id                     | 1                                                            |
| Autor                  | Daniela Hernández Valenzuela                                 |
| Fecha de creación      | 01 de Septiembre del 2018                                    |
| Fecha de actualización | 06 de Septiembre del 2018                                    |
| Actor                  | Jugador                                                      |
| Descripción            | Permite al usuario iniciar sesión                            |
| Precondiciones         | El jugador tiene una cuenta creada                           |
| Flujo Normal           | 1.  El sistema solicita correoelectronico y contraseña<br />2. El jugador ingresa su correoelectronico y contraseña<br />3. El jugador presiona el boton "Iniciar Sesion"<br />4. El sistema valida los campos (FA. 1) (EX. 1)<br /> |
| Flujos Alternos        | **FA 1 - Correo Electronico o Contraseña incorrectos**<br />1. El sistema muestra mensaje: "Correo electronico o contraseña incorrectos"<br />2. El sistema vacia los campos<br />3. Regresa al paso 2 del Flujo Normal |
| Excepciones            | **EX 1 - Error de conexión con la BD**<br />1. El sistema muestra mensaje: "Error de conexión con la Base de Datos"<br /><br />2. Fin del CU |
| Postcondiciones        | El sistema muestra el dashboard                              |
| Include                |                                                              |
| Extends                | Registrar Cuenta                                             |