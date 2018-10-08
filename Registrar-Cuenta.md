| REGISTRAR CUENTA       |                                                              |
| ---------------------- | ------------------------------------------------------------ |
| Id                     | 2                                                            |
| Autor                  | Daniela Hernández Valenzuela                                 |
| Fecha de creación      | 01 de Septiembre del 2018                                    |
| Fecha de actualización | 06 de Septiembre del 2018                                    |
| Actor                  | Jugador                                                      |
| Descripción            | Permite al jugador crear una cuenta para poder inciar sesión |
| Precondiciones         | El jugador tiene una cuenta creada                           |
| Flujo Normal           | 1.  El sistema solicita correoelectronico y contraseña<br />2. El jugador ingresa su correoelectronico y contraseña<br />3. El sistema verifica que no se haya creado una cuenta con ese correoelectronico<br />4. El sistema envía un código de activación<br />5. El sistema envía mensaje "Se ha enviado un codigo de activacion a tu correo electrónico" (EX 1)<br />6. El sistema habilita el campo para ingresar el código<br />7. El jugador ingresa el código que llegó a su correoelectronico (FA 1)<br />8. El sistema válida que el código enviado sea el mismo que el ingresado por el jugador<br />9. El sistema habilita el botón "Registrar cuenta" (EX 2)<br />10. Fin del CU |
| Flujos Alternos        | **FA 1 - No llego ningun código de activación**<br />1. El jugador presiona el boton "Reenviar código"<br />2. El sistema envia mensaje "Se ha enviado el código a tu correo electronico"<br />3. Regresa al paso 6 del Flujo Normal |
| Excepciones            | **EX 1 - Error al enviar código**<br />1. El sistema muestra mensaje "Tenemos problemas para enviarte tu código, intenta nuevamente"<br />2. Fin del CU<br /><br />**EX 2 - Error de conexion con la base de datos**<br />1. El sistema envia mensaje "Error de conexion con la base de datos"<br />2. Fin del CU |
| Postcondiciones        | El jugador queda registrado                                  |
| Include                |                                                              |
| Extends                |                                                              |