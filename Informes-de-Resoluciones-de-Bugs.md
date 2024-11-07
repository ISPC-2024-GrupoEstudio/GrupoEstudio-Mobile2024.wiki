# Informe de Resolución de Bug 001

ID del Bug: BUG-TC006-001
Título: El sistema permite el registro de usuario con datos inválidos
Estado: Cerrado
Fecha de Resolución: 22/10/2024
Resuelto por: Milena Gimenez


Descripción del Problema:

La aplicación permitía el registro de usuarios con datos inválidos, como nombres y apellidos con caracteres numéricos, un DNI de longitud incorrecta, y correos electrónicos con formato incorrecto. Esta falta de validación comprometía la integridad de los datos en la base de datos y afectaba la experiencia de usuario, ya que los usuarios podían ingresar información incorrecta sin ser notificados.

Causa Raíz:

Durante el desarrollo inicial del formulario de registro, no se incluyeron validaciones específicas para los campos de nombre, apellido, DNI y correo electrónico. Esto permitía que datos inválidos fueran procesados y almacenados sin restricciones.

Acciones Tomadas:

 - Implementación de Validaciones en el Registro:
  - Se añadió una verificación para evitar caracteres numéricos en los campos de nombre y apellido.
- Se estableció una validación de longitud para el campo DNI, asegurando que cumpla con el formato requerido.
 - Se implementaron validaciones de formato para el campo de correo electrónico, garantizando que cumpla con los estándares de email.

    Mensajes de Error Específicos:
        Se desarrollaron mensajes de error claros que informan al usuario sobre la invalidez de los datos ingresados en cada campo.
        La interfaz de usuario se actualizó para mostrar estos mensajes en tiempo real cuando se detectan datos incorrectos.

    Pruebas Manuales de Validación:
        Se realizaron pruebas exhaustivas para garantizar que la funcionalidad de registro no permita datos inválidos en ningún campo.
        Se confirmó que los mensajes de error se muestran de manera adecuada para cada tipo de error.

    Actualización de la Aplicación:
        Se lanzó una nueva versión de la aplicación que incluye estas validaciones mejoradas en el formulario de registro.

Resultados de la Prueba:

Caso Positivo:
El registro se completa exitosamente cuando el usuario ingresa datos válidos en todos los campos.
La aplicación ahora rechaza cualquier intento de registro con información incorrecta.

Caso Negativo:
Si se ingresan caracteres numéricos en el campo de nombre o apellido, aparece un mensaje: "El nombre y apellido no pueden contener números."
Si el DNI excede la longitud permitida, se muestra: "El DNI debe tener la longitud correcta."
Si el correo electrónico no tiene el formato adecuado, aparece: "El formato del correo electrónico no es válido."

Evidencia:

https://drive.google.com/drive/folders/1OkS8t5r_dYgEpAC-ii3E8YlxRkj-iW2D

Los mensajes de error para cada tipo de validación fallida.
El proceso de registro exitoso con datos válidos.
La mejora en la estabilidad del sistema tras la implementación de estas validaciones.

Entorno de Prueba:

Sistema Operativo: Android 14
Versión de la App: v1.1
Dispositivo: Samsung Galaxy S21
Conexión: Estable (Wi-Fi)

Impacto de la Solución:

La solución incrementa la calidad de los datos almacenados en la base de datos al:

Mejorar la Integridad de Datos: Solo se permite el ingreso de información válida, evitando datos corruptos o inválidos.
Aumentar la Usabilidad: Los usuarios reciben retroalimentación clara y oportuna, lo cual mejora su experiencia y facilita el proceso de registro.
Evitar Problemas en Análisis de Datos: Al asegurar que los datos en la base son correctos, se evita que datos erróneos impacten en análisis y reportes.

Etiquetas:

#Funcional #Validación #RegistroUsuario #ManejoDeErrores #IntegridadDeDatos #Estabilidad #Seguridad

Comentarios Finales:

Este bug ha sido resuelto satisfactoriamente. Se recomienda revisar regularmente los campos de entrada críticos en futuras versiones para mantener la calidad de los datos. Además, se sugiere documentar estas validaciones en el manual de desarrollo como referencia para el equipo.

Fecha de Cierre: 22/10/2024
Cerrado por: Equipo de QA


***
# **Informe de Resolución de Bug 002**

**ID del Bug: BUG-TC010-002**
**Título**: La descripción del producto no aparece al seleccionar un producto individual
**Estado**: Cerrado
**Fecha de Resolución**: 05/11/2024
**Resuelto por**: Florencia Noel Carrillo
**TK relacionado a la corrección del Bug**: TK62 #145 


**Descripción del Problema:**

Al seleccionar un producto individual en la sección de productos de la aplicación, la descripción del mismo no se muestra en la pantalla de detalles. Esta falta de información afecta la experiencia del usuario, ya que impide que el usuario obtenga una visión completa del producto antes de realizar una posible compra.

**Causa Raíz:**

Se identificó que el problema estaba relacionado con un fallo en la carga del modelo de datos en el backend, específicamente en la API que gestiona los detalles de productos individuales. La respuesta de la API omitía el campo de descripción, lo que provocaba que la interfaz no pudiera mostrar esta información.

**Acciones Tomadas:**
 Corrección en la API de Productos:
 Se ajustó el modelo de datos en el backend para incluir el campo de descripción en la respuesta de la API.
 Se realizó una revisión de la lógica de conexión con la base de datos para asegurar que el campo de descripción esté presente y correctamente cargado.

**Actualización en el Frontend:**
  -Se realizó una modificación en el frontend para que la descripción del producto sea visible en la pantalla de detalles cuando esté disponible en la respuesta de la API.
  -Se agregaron mensajes de error para gestionar los casos en los que la descripción no esté disponible, alertando al usuario de manera adecuada.

**Pruebas Manuales y de API:**
  -Se llevaron a cabo pruebas manuales para asegurar que la descripción del producto aparece correctamente para cada producto seleccionado.
 -Se verificaron los endpoints de la API con herramientas de prueba para confirmar que el campo de descripción está presente en todas las respuestas de productos individuales.

 **Actualización de la Aplicación:**
  -Se lanzó una actualización de la aplicación que incluye la corrección de la visualización de la descripción del producto.

**Resultados de la Prueba:**

Caso Positivo:
  -La descripción del producto se muestra correctamente cuando se selecciona un producto en la lista.
  -La información completa del producto, incluida la descripción, aparece en la pantalla de detalles sin errores.

**Evidencia**:

![Image](https://github.com/user-attachments/assets/3e02b54c-75fb-491e-b3e4-b85f612aa4cf)
![Image](https://github.com/user-attachments/assets/134a0f0a-edcb-4942-9faf-80b8a170610c)
![Image](https://github.com/user-attachments/assets/83dddedb-ef91-4ea1-bf75-4bbc1916ae59)



**Entorno de Prueba:**

Sistema Operativo: Android 14
Versión de la App: v1.1
Dispositivo: Samsung Galaxy S10
Conexión: Wi-Fi

**Impacto de la Solución:**

-La solución mejora la experiencia de usuario al:

Asegurar la Disponibilidad de Información Completa: Los usuarios ahora pueden ver la descripción completa de cada producto, lo que facilita la toma de decisiones.
Optimizar la Experiencia de Usuario: Se ofrece una experiencia de compra más confiable y completa, lo que puede ayudar a reducir las tasas de abandono y mejorar la satisfacción del usuario.

**Etiquetas**:

#Funcional #Regresión #Usabilidad #InformaciónCompleta #ExperienciaDeUsuario

**Comentarios Finales:**

El bug ha sido resuelto satisfactoriamente. Se recomienda monitorear regularmente la conexión con la base de datos para evitar problemas similares en futuras actualizaciones. Además, se sugiere documentar esta lógica en el manual de desarrollo y realizar pruebas de regresión para asegurar la consistencia en futuras versiones.

Fecha de Cierre: 05/11/2024
Cerrado por: Equipo de QA

***
# ***Informe de Resolución de Bug 003***
**ID del Bug: BUG-TC035-003**
**Título**: El ícono del ojo para visualizar la contraseña no estaba implementado.
**Estado**: Cerrado
**Fecha de Resolución**: 02/11/24
**Resuelto por**: Milena Gimenez

***Descripción del Problema:***
El ícono del ojo que permite alternar entre mostrar y ocultar la contraseña no estaba presente en la pantalla de inicio de sesión. Esto afectaba la usabilidad y la experiencia del usuario durante el proceso de autenticación.

***Causa Raíz:***
Se identificó que el componente del ícono no fue implementado en el frontend durante la fase de desarrollo inicial. La funcionalidad no estaba incluida en el código relacionado con la interfaz del campo de contraseña.

***Acciones Tomadas:***
Implementación del Ícono: Se agregó el ícono del ojo al campo de contraseña en la pantalla de inicio de sesión.
Asignación de Eventos: Se implementaron los eventos de clic para alternar entre mostrar y ocultar la contraseña.
Pruebas Manuales: Se realizaron pruebas manuales para verificar que la funcionalidad se comporta según lo esperado.
Pruebas de Revisión: El equipo de QA validó el caso utilizando la API de pruebas.

***Resultados de la Prueba:***
Caso Positivo:
Al hacer clic en el ícono de ojo, la contraseña se muestra en texto claro.
Al volver a hacer clic, la contraseña se oculta nuevamente como puntos o asteriscos.
Caso Negativo:
Se verificó que la visibilidad de la contraseña no permanece activa por defecto.
Al recargar la pantalla, la contraseña permanece oculta por seguridad.

***Evidencia:***
Se adjunta captura de pantalla que muestra el comportamiento esperado del ícono del ojo y su correcta implementación.
![Image](https://github.com/user-attachments/assets/d1d33bd2-67e3-4d1a-9d54-f73b0fb09db7)



***Entorno de Prueba:***
Sistema Operativo: Android 14
Versión de la App: v1.0
Dispositivo: Samsung Galaxy S10
Conexión: Wi-Fi

*Impacto de la Solución:*
La usabilidad del campo de contraseña se ha mejorado, permitiendo a los usuarios alternar entre mostrar y ocultar la contraseña. Esto reduce la probabilidad de errores de entrada y mejora la experiencia del usuario.

***Etiquetas:***
#Funcional #Usabilidad #UI #PasswordVisibility #ManualTesting #Seguridad

***Comentarios Finales:***
Este bug ha sido resuelto satisfactoriamente. La funcionalidad del ícono del ojo ya está operativa y fue aprobada por el equipo de QA. Se recomienda mantener esta funcionalidad en futuras versiones y documentar su lógica en el manual de desarrollo.

Fecha de Cierre: 02/11/24
Cerrado por: Milena Gimenez

***
# Informe de Resolución de Bug 004

ID del Bug: BUG-TC034 + TC028-004
Título: La política de reintento de contraseñas no está implementada
Estado: Cerrado
Fecha de Resolución: 31/10/2024
Resuelto por: Florencia Castelucci




Descripción del Problema:
La aplicación no contaba con una política de reintento de contraseñas, permitiendo intentos ilimitados de ingreso de contraseñas incorrectas sin aplicar bloqueos temporales ni desafíos adicionales (como un captcha). Esta falta de control comprometía la seguridad de la aplicación, ya que abría la posibilidad a ataques de fuerza bruta.

Causa Raíz:
Se identificó que en la fase de desarrollo inicial no se implementó una lógica de restricción de intentos fallidos de inicio de sesión. Esto permitía que los usuarios realizaran intentos ilimitados sin restricciones.

Acciones Tomadas:
Implementación de Política de Reintento de Contraseñas:
Se desarrolló una política que limita los intentos de contraseña fallidos a cinco.
Tras el quinto intento fallido, el sistema desactiva el botón de "Login" por un período de cinco minutos.
Se añadió un contador visual que informa al usuario del tiempo de espera restante, de 5:00 a 00:00, hasta que el botón se habilite nuevamente.
Contador de Intentos Fallidos:
Se implementó un contador que incrementa de 1 a 5 con cada intento fallido de inicio de sesión.
Este contador se reinicia automáticamente tras el período de espera de cinco minutos o al ingresar correctamente la contraseña.
Pruebas Manuales y de Temporización:
Se realizaron pruebas manuales para verificar que el contador incrementa correctamente con cada intento fallido.
Se validó que el bloqueo del botón de "Login" se active tras el quinto intento fallido y que el temporizador regresivo funcione de manera adecuada.
Se probaron diferentes dispositivos para asegurar la consistencia del temporizador y el correcto funcionamiento de la política de reintentos.




Evidencia:
Se adjuntan capturas de pantalla que muestran:

El contador de intentos fallidos en acción.

![Image](https://github.com/user-attachments/assets/15a2e43f-9405-47f1-9812-e7c4316d0b0d)

La pantalla de inicio de sesión con el temporizador de 5 minutos visible tras el quinto intento fallido.

![Image](https://github.com/user-attachments/assets/02e4e187-eeae-4a4e-8da2-7614c2bf41e6)



Entorno de Prueba:
Versión de la App: v1.0
Dispositivo: Motorola G20
Conexión: Estable

Impacto de la Solución:
La implementación de esta política de reintentos mejora la seguridad de la aplicación al:
Reducir la Vulnerabilidad a Ataques de Fuerza Bruta: La restricción de intentos fallidos protege la aplicación contra intentos consecutivos de ingreso no autorizado.
Mejorar la Experiencia del Usuario: El contador visual informa al usuario sobre el tiempo de espera, manteniéndolo informado y evitando frustraciones.
Cumplir con los Estándares de Seguridad: Esta medida alinea la aplicación con las prácticas recomendadas de seguridad para autenticación.
Etiquetas:
#Seguridad #Login #PolíticaDeContraseña #ManejoDeErrores #ExperienciaDeUsuario #ManualTesting

Comentarios Finales:
El bug ha sido resuelto exitosamente. Se recomienda incluir esta lógica de reintentos en el manual de desarrollo y monitorear regularmente el comportamiento del sistema para asegurar que la política de bloqueo funcione correctamente en todas las versiones futuras.

Fecha de Cierre:3/11/2024
Cerrado por: Equipo de QA

***
# Informe de Resolución de Bug 005

ID del Bug: BUG-TC036-005
Título: El botón "Volver Atrás" no está implementado en la sección de Editar Perfil
Estado: Cerrado
Fecha de Resolución: 31/10/2024
Resuelto por: Valentina Angeletti

Descripción del Problema:
En la sección de Editar Perfil de la aplicación, se observó la ausencia del botón "Volver Atrás", lo que dificulta la navegación del usuario al no contar con una manera clara de regresar a la pantalla anterior o al menú principal. Esta falta de funcionalidad afecta la experiencia del usuario, generando confusión y una percepción de navegación limitada.

Causa Raíz:
La implementación inicial de la interfaz de Editar Perfil no incluyó el botón de retroceso, lo que impide al usuario regresar fácilmente. Este fallo en el diseño de la interfaz fue causado por una omisión en los requisitos de la pantalla de edición de perfil.

Acciones Tomadas:
Adición del Botón "Volver Atrás" en la Interfaz:
Se agregó un botón de retroceso en la barra de herramientas de la pantalla de Editar Perfil.
El botón se implementó usando los componentes estándar de navegación de Android Studio en Java, asegurando su compatibilidad con la arquitectura de la aplicación.
Funcionalidad de Navegación:
Se programó el botón para que, al hacer clic, lleve al usuario de regreso a la sección anterior o al menú principal.
Se incluyó una verificación para asegurar que el botón funcione de manera consistente en diferentes resoluciones de pantalla y dispositivos.
Pruebas de Navegación y UI:
Se realizaron pruebas en varios dispositivos Android para validar que el botón es visible y funcional en diferentes resoluciones y tamaños de pantalla.
Se probó el flujo de navegación para confirmar que el usuario puede regresar sin problemas desde Editar Perfil a la pantalla de Perfil o el menú principal.
Actualización de la Aplicación:
Se liberó una actualización de la aplicación que incluye el botón de retroceso en la pantalla de Editar Perfil.

Resultados de la Prueba:
Caso Positivo:
El botón "Volver Atrás" es visible y permite al usuario regresar sin problemas a la pantalla anterior.
La navegación es fluida y se ajusta correctamente a diversas resoluciones de pantalla.




Entorno de Prueba:
Sistema Operativo: Android 13
Versión de la App: v1.0
Dispositivo: Samsung Galaxy A12
Conexión: Wi-Fi

Impacto de la Solución:
La inclusión del botón de retroceso mejora la experiencia de usuario al:
Facilitar la Navegación: Los usuarios pueden regresar fácilmente a la pantalla de Perfil o el menú principal, lo que reduce la confusión y mejora la usabilidad.
Incrementar la Satisfacción del Usuario: Proporciona una interfaz de usuario más intuitiva, lo que favorece la percepción de la aplicación como fácil de usar y bien estructurada.

Etiquetas:
#Funcional #UI #Usabilidad #Navegación #EditarPerfil #ExperienciaDeUsuario #ManualTesting

Comentarios Finales:
Este bug ha sido solucionado exitosamente. Se recomienda realizar revisiones periódicas de la funcionalidad de navegación para mantener la usabilidad de la aplicación en futuras versiones. Además, se sugiere documentar esta mejora en el manual de diseño para futuras actualizaciones de la interfaz.

Fecha de Cierre: 4/11/2024
Cerrado por: Equipo de QA

***
# **Informe de Resolución de Bug 006**

ID del Bug: BUG-TC037-006
Título: La foto de perfil no permanece guardada al navegar entre secciones
Estado: Cerrado
Fecha de Resolución: 06/11/2024
Resuelto por: Valentina Angeletti


**Descripción del Problema:**
Después de agregar una foto de perfil en la sección Editar Perfil y guardar los cambios, la foto de perfil no permanecía guardada al navegar entre diferentes secciones de la aplicación. Esta inconsistencia afectaba la experiencia del usuario al no mantener los datos visuales de su perfil de manera persistente.

**Causa Raíz:**
El problema surgió debido a que la foto de perfil no se actualizaba correctamente en la base de datos. La aplicación no estaba recuperando y mostrando la imagen guardada al regresar a la sección Perfil.

**Acciones Tomadas:**

- Actualización de la Base de Datos: Se implementó un proceso para asegurar que la foto de perfil se actualice correctamente en la base de datos al guardar los cambios.
- Recuperación de Datos: Se modificó la lógica de la aplicación para que recupere y muestre la foto de perfil desde la base de datos cada vez que el usuario accede a la sección Perfil.
- Pruebas Manuales: Se realizaron pruebas manuales para verificar que la foto de perfil se mantenga visible y guardada al navegar entre diferentes secciones de la aplicación.

**Resultados de la Prueba:**
- Caso Positivo:
    - Al guardar una nueva foto de perfil, esta permanece visible y guardada al navegar entre secciones y al regresar a la sección Perfil.

**Entorno de Prueba:**

Versión de la App: v1.0
Dispositivo: Samsung Galaxy A12
Conexión: Wi-Fi

**Impacto de la Solución:**
La solución implementada asegura que la foto de perfil se mantenga persistente y visible, mejorando la consistencia visual del perfil de usuario y la confianza en la aplicación al garantizar que los cambios se guardan correctamente.

**Etiquetas:**
#Funcional #UI #Usabilidad #EditarPerfil #Navegación #Persistencia

**Comentarios Finales:**
El bug ha sido resuelto de forma satisfactoria. La funcionalidad de persistencia de la foto de perfil está operativa y ha sido aprobada por el equipo de QA. Se recomienda documentar este proceso de actualización y recuperación de datos en el manual de desarrollo para futuras referencias.

Fecha de Cierre: 06/11/2024
Cerrado por: Valentina Angeletti

***

# *Informe de Resolución de Bug 007*
*ID del Bug: BUG-TC038-007*
*Título*: Validación del campo DNI en el formulario de registro
*Estado*: Cerrado
*Fecha de Resolución:* 05/11/2024
*Resuelto por:* Florencia Castelucci

*Descripción del Problema:*
La aplicación se cerraba inesperadamente al hacer clic en "Registrar" cuando el campo DNI estaba vacío. Este error impactaba directamente en la estabilidad de la aplicación y afectaba la experiencia del usuario en el proceso de registro.

*Causa Raíz:*
El problema surgió debido a la falta de validaciones en el campo DNI del formulario de registro, permitiendo que el usuario intentara registrar datos incompletos o incorrectos en ese campo.

*Acciones Tomadas:*
Implementación de Validaciones: Se añadieron validaciones en el formulario de registro para el campo DNI que:

- Aseguran que el campo no esté vacío.
- Restringen el ingreso de caracteres no numéricos.
- Verifican la longitud correcta del DNI.

Manejo de Errores: Se mostraron mensajes de error específicos cuando el campo DNI está vacío, contiene caracteres no numéricos o tiene una longitud incorrecta.
*Pruebas Manuales*: Se realizaron pruebas manuales para verificar que las validaciones se comporten como se espera y que el registro se complete solo con datos válidos.

*Resultados de la Prueba:*

  *Caso Positivo:*
     Al ingresar un DNI válido, el registro se completa sin problemas.
  *Caso Negativo:*
     Si el campo DNI está vacío, contiene caracteres no numéricos o no cumple con la longitud esperada, el sistema muestra mensajes de error claros y evita el registro.


*Entorno de Prueba:*

 
 Versión de la App: v1.0
 Dispositivo: Motorola G20
 Conexión: Estable

*Impacto de la Solución:*
La implementación de estas validaciones asegura que el campo DNI contenga únicamente datos válidos antes de proceder con el registro, mejorando la integridad de los datos en la base de datos y optimizando la experiencia del usuario al prevenir el cierre inesperado de la aplicación.

*Etiquetas*:
#Funcional #Validación #UI #Registro #Seguridad #IntegridadDeDatos #ManualTesting

*Comentarios Finales:*
El bug ha sido resuelto de forma satisfactoria. La funcionalidad de validación en el campo DNI está operativa y ha sido aprobada por el equipo de QA. Se recomienda mantener esta lógica de validación en futuras versiones y documentarla en el manual de desarrollo.

*Fecha de Cierre: 05/11/2024*
*Cerrado por: Florencia Castelucci*