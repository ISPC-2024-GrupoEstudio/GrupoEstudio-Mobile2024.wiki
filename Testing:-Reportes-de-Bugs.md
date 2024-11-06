#12 

# ** Reporte de Bug 001**

**ID del Bug: BUG-TC006-001**
**TC006: ES CASO DE PRUEBA NEGATIVO** 

 -Título: El sistema permite el registro de usuario con datos inválidos

- Nombre del tester: Saidi Taoufik

-  Fecha: 18/09/2024

- Aplicación y versión:

- Aplicación: Pet Boutique App

- Versión: 1.0

- Ambiente del Tester:

 Sistema Operativo: Android (versión 14)

Dispositivo: Samsung Galaxy S21

- Conexión a internet: Estable

-  Descripción del problema:

Al intentar registrar un usuario con datos inválidos en la aplicación, el sistema permite completar el registro de manera exitosa en lugar de mostrar mensajes de error indicando la invalidez de los datos ingresados. Esto incluye nombres numéricos, DNIs demasiado largos, 

- Impacto:

Este fallo puede permitir que usuarios ingresen datos incorrectos en la base de datos, lo que compromete la integridad de la información y causa confusión en la experiencia de usuario. Además, puede generar datos corruptos o inservibles, afectando el análisis y la gestión de los usuarios en la plataforma.

-  Pasos para reproducir el bug:

Acceder a la sección de registro de la aplicación móvil.
Ingresar los siguientes datos inválidos:
Nombre: 7777
Apellido: 7777
Correo electrónico: dolor@gmail.com
DNI: 99999999999999
Contraseña: *********
Confirmar Contraseña: ********
Hacer clic en el botón de registro.
El sistema permite completar el registro exitosamente, mostrando el mensaje "Registro exitoso" en lugar de advertir sobre los datos inválidos.

-Resultado obtenido:

El registro se completa con éxito a pesar de que los datos ingresados son inválidos, como un nombre numérico, un DNI de longitud incorrecta

-  Resultado esperado:

El sistema debería validar los datos ingresados y mostrar mensajes de error específicos para cada campo inválido (por ejemplo, nombre con caracteres numéricos, DNI demasiado largo, ) y no permitir que el registro se complete.
Prioridad: Crítica


-  Captura de pantalla:

![Image](https://github.com/user-attachments/assets/9f3eb2a0-bce2-4dcb-a8f3-13e2039752d6)

***


#71 

# ** Reporte de Bug 002**

ID del Bug: BUG-TC010-002
Título: La descripción del producto no aparece al seleccionar un producto individual.
Severidad: Alta
Prioridad: Alta
Estado: Abierto
Versión Afectada: v1.0
Fecha del Informe: 30/10/2024
Reportado por: Taoufik Saidi

**Descripción del Problema:**
 Al hacer clic en un producto individual en la lista de productos, no se muestra la descripción correspondiente del mismo. Esto afecta la funcionalidad básica y la experiencia del usuario al no proporcionar información clave sobre el producto seleccionado.

**Pasos para Reproducir:**


1. Iniciar la aplicación móvil Pet Boutique.
2. Navegar a la sección de Productos.
3. Seleccionar cualquier producto de la lista.
4. Observar que la pantalla de detalles del producto no muestra la descripción.

**Resultado Esperado:**
Al seleccionar un producto, debería mostrarse toda la información relevante, incluida la descripción del producto.

**Resultado Real:**
Al seleccionar un producto, la descripción no aparece. Sólo se muestra el nombre, el precio, y la imagen (en caso de que esté disponible).

**Evidencia**:
(Ver el excel del test cases)

**Entorno**:
Sistema Operativo: Android 14
Versión de la App: v1.0
Dispositivo: Samsung Galaxy S10
Conexión: Wi-Fi

**Posible Impacto:**
Los usuarios no podrán acceder a información esencial sobre los productos, lo que puede afectar negativamente la toma de decisiones y provocar la pérdida de ventas.

**Etiquetas:**
#Funcional
#Regresión
#Usabilidad
Comentarios:
Este problema podría estar relacionado con un error en la carga del modelo o con la conexión a la base de datos. Se recomienda revisar la lógica del backend y verificar la respuesta de la API para productos individuales.


***
# **Reporte de Bug 003**
ID del Bug: BUG-TC035-003
Título: El ícono del ojo para visualizar la contraseña no está implementado.
Severidad: Media
Prioridad: Alta
Estado: Abierto
Versión Afectada: v1.0
Fecha del Informe: 30/10/2024
Reportado por: Taoufik Saidi

**Descripción del Problema:**
Al intentar usar el ícono del ojo en el campo de contraseña para alternar entre mostrar y ocultar la contraseña, se detectó que el ícono no está implementado. Esta falta afecta la experiencia del usuario al no permitirle verificar visualmente la contraseña mientras la escribe.

**Pasos para Reproducir:**

1. Iniciar la aplicación móvil Pet Boutique.
2. Navegar a la pantalla de Inicio de Sesión 
3. Localizar el campo Contraseña.
4. Intentar encontrar el ícono de ojo junto al campo de contraseña.
5. Comprobar si el ícono está presente y permite alternar la visibilidad de la contraseña.

**Resultado Esperado:**
El ícono del ojo debería estar visible junto al campo de contraseña.
Al hacer clic en el ícono, la contraseña debería mostrarse en texto claro.
Al hacer clic nuevamente, la contraseña debería ocultarse con puntos o asteriscos.
Resultado Real:
El ícono del ojo no está presente en la pantalla, impidiendo al usuario alternar entre mostrar y ocultar la contraseña.

**Evidencia**:
![ojo de visualizacion](https://github.com/user-attachments/assets/d0a86d38-8e01-4c4b-a1f6-ce7161511375)

**Entorno**:
Sistema Operativo: Android 14
Versión de la App: v1.0
Dispositivo: Samsung Galaxy S10
Conexión: Wi-Fi

**Posible Impacto:**

- **La ausencia de esta funcionalidad puede provocar errores de ingreso de contraseña, lo que podría generar frustración en los usuarios.**
- **Afecta la usabilidad del proceso de autenticación al no permitir que el usuario verifique su contraseña.**

**Etiquetas**:
#Funcional
#Usabilidad
#UI
#PasswordVisibility
#ManualTesting
#Seguridad 

**Comentarios:**
Este problema podría ser resultado de un olvido en la implementación del ícono en el frontend o de un fallo en los eventos asociados al botón de visibilidad. Se recomienda revisar el diseño y los scripts del campo de contraseña para asegurar que el ícono se implemente correctamente y funcione según lo esperado.

***

# **Reporte de Bug 004**
ID del Bug: BUG-TC034 + TC028-004
Título: La política de reintento de contraseñas no está implementada.
Severidad: Media
Prioridad: Alta
Estado: Abierto
Versión Afectada: v1.0
Fecha del Informe: 30/10/2024
Reportado por: Taoufik Saidi

**Descripción del Problema:**
Se ha detectado que el sistema no implementa una política de reintento de contraseñas. Los usuarios pueden intentar múltiples veces ingresar una contraseña incorrecta sin recibir bloqueos temporales ni desafíos adicionales (como un captcha). Esta falta de control compromete la seguridad del sistema, permitiendo potencialmente ataques de fuerza bruta.

**Pasos para Reproducir:**
Iniciar la aplicación móvil Pet Boutique.
Intentar iniciar sesión con un nombre de usuario válido y una contraseña incorrecta.
Repetir el proceso cinco veces consecutivas con contraseñas erróneas.
Intentar nuevamente tras el quinto intento fallido.
Observar si el sistema permite nuevos intentos sin restricción o aplica alguna política de bloqueo.

**Resultado Esperado:**
El sistema debe limitar el número de intentos fallidos de contraseña. Al alcanzar el límite establecido, el sistema debería:
Bloquear temporalmente los intentos adicionales durante un tiempo definido.
O presentar un captcha u otro desafío para permitir nuevos intentos.

**Resultado Real:**
El sistema permite intentos de contraseña ilimitados sin aplicar ninguna política de bloqueo o restricción. Esto compromete la seguridad del sistema.

**Evidencia:**


**Entorno:**
Sistema Operativo: Android 14
Versión de la App: v1.0
Dispositivo: Samsung Galaxy S10
Conexión: Wi-Fi

**Posible Impacto:**
Seguridad: Permitir intentos ilimitados de contraseña abre la posibilidad a ataques de fuerza bruta.
Experiencia del Usuario: Falta de mecanismos de seguridad puede generar desconfianza entre los usuarios.
Regulaciones: La ausencia de esta política podría ser contraria a los estándares de seguridad establecidos.

**Etiquetas:**
#Seguridad #Login #PolíticaDeContraseña #ManualTesting

**Comentarios:**
Este problema puede estar relacionado con una falta de lógica en el backend para gestionar el número de intentos fallidos. Se recomienda implementar una política que limite los intentos e incluya retrasos progresivos o captchas para nuevos intentos. También se sugiere verificar si esta funcionalidad está deshabilitada por error o no fue incluida en los requerimientos iniciales.

Fecha de Cierre (Prevista): 30/10/2024
Asignado a: o equipo responsable


***

# **Reporte de Bug 005**
ID del Bug: BUG-TC036-005
Título: El botón "Volver Atrás" no está implementado en la sección de Editar Perfil.
Severidad: Media
Prioridad: Alta
Estado: Abierto
Versión Afectada: v1.0
Fecha del Informe: 30/10/2024
Reportado por: Taoufik Saidi

**Descripción del Problema:**
En la sección de Editar Perfil de la aplicación, se detectó la ausencia del botón "Volver Atrás". Esta falta afecta la navegación del usuario al no permitirle regresar fácilmente a la sección anterior o al menú principal, lo que puede generar confusión y afectar la experiencia de usuario.

**Pasos para Reproducir:**

1. Iniciar la aplicación móvil Pet Boutique.
2. Navegar a la sección Perfil.
3. Seleccionar la opción Editar Perfil.
4. Intentar localizar el botón "Volver Atrás" en la interfaz de la sección.
5. Comprobar si el botón está presente y es funcional.

**Resultado Esperado:**
El botón "Volver Atrás" debería estar visible y funcional en la sección de Editar Perfil, permitiendo al usuario regresar fácilmente a la sección anterior o al menú principal.

**Resultado Real:**
El botón "Volver Atrás" no está presente en la interfaz, lo que impide al usuario retornar a la sección anterior desde Editar Perfil.

**Evidencia:**

**Entorno**:
Sistema Operativo: Android 14
Versión de la App: v1.0
Dispositivo: Samsung Galaxy S10
Conexión: Wi-Fi
**Posible Impacto:**
La falta de un botón de retroceso afecta la navegación y la experiencia del usuario, generando dificultad para regresar a otras secciones sin salir de la pantalla de Editar Perfil. Esto puede disminuir la satisfacción del usuario y su percepción de usabilidad de la aplicación.

**Etiquetas:**
#Funcional #UI #Usabilidad #Navegación #EditarPerfil #ManualTesting

**Comentarios:**
Se recomienda verificar que el botón "Volver Atrás" esté implementado correctamente en todos los dispositivos y resoluciones, y que funcione según lo esperado.


***



# **Reporte de Bug 006**
**ID del Bug: BUG-TC037-006**
Título: La foto de perfil no permanece guardada al navegar entre secciones.
Severidad: Media
Prioridad: Alta
Estado: Abierto
Versión Afectada: v1.0
Fecha del Informe: 30/10/2024
Reportado por: Taoufik Saidi

**Descripción del Problema:**
Después de agregar una foto de perfil en la sección Editar Perfil y guardar los cambios, la foto de perfil no permanece guardada al navegar entre diferentes secciones de la aplicación. El nombre de usuario, sin embargo, se conserva correctamente. Esta inconsistencia afecta la experiencia del usuario al no mantener los datos visuales de su perfil de manera persistente.

**Pasos para Reproducir:**

1. Iniciar la aplicación móvil Pet Boutique.
2. Navegar a la sección Perfil.
3. Seleccionar la opción Editar Perfil.
4. Agregar o actualizar la foto de perfil seleccionando una imagen desde la galería del dispositivo.
5. Guardar los cambios realizados.
6. Navegar a otra sección de la aplicación, como Productos o Carrito.
7. Regresar nuevamente a la sección Perfil.
8. Verificar si la foto de perfil agregada sigue visible y guardada.

**Resultado Esperado:**
La foto de perfil debería permanecer visible en la sección Perfil después de guardar los cambios y debería mantenerse guardada correctamente, incluso al cambiar entre secciones o al regresar al menú de navegación.

**Resultado Real:**
La foto de perfil no se mantiene guardada y no es visible al regresar a la sección Perfil después de navegar a otras secciones. Sin embargo, el nombre de usuario permanece guardado correctamente.

Evidencia:
----

**Entorno:**
Sistema Operativo: Android 14
Versión de la App: v1.0
Dispositivo: Samsung Galaxy S10
Conexión: Wi-Fi
**Posible Impacto:**
La falta de persistencia en la foto de perfil afecta la consistencia visual del perfil de usuario y puede generar confusión o frustración, disminuyendo la confianza del usuario en la aplicación al ver que ciertos cambios no se guardan correctamente.

**Etiquetas**:
#Funcional #UI #Usabilidad #EditarPerfil #Navegación #Persistencia

**Comentarios**:
Se recomienda realizar pruebas adicionales para verificar la persistencia de la foto de perfil después de cerrar y volver a iniciar sesión, y en diferentes dispositivos o plataformas para identificar si el problema es específico de un entorno o dispositivo.


***
# Reporte de Bug 007
ID del Bug: BUG-TC038-007
- Título: Error crítico al registrar usuario con campo DNI vacío

Nombre del tester: Florencia Castelucci

Fecha: 03/11/2024

Aplicación y versión:

Aplicación: Pet Boutique App
Versión: 1.0
Ambiente del Tester:

Dispositivo: Motorola G20
Conexión a internet: Estable
Descripción del problema:

Al intentar registrar un usuario en la aplicación con el campo DNI vacío, la aplicación falla y se cierra inesperadamente al hacer clic en el botón de registro. En lugar de mostrar un mensaje de error indicando que el campo es obligatorio, la aplicación arroja una excepción que provoca su cierre, impidiendo al usuario continuar.

Impacto:

Este fallo afecta la experiencia del usuario al no permitirle completar el registro en caso de omitir el DNI, lo que puede causar frustración y desconfianza en la aplicación. Además, el cierre inesperado puede generar errores no controlados, afectando la estabilidad y la percepción de calidad de la aplicación.

Pasos para reproducir el bug:

Acceder a la sección de registro de la aplicación móvil.
Ingresar los siguientes datos:
Nombre: Juan
Apellido: Pérez
Correo electrónico: juan.perez@gmail.com
DNI: (dejar este campo vacío)
Contraseña: ********
Confirmar Contraseña: ********
Hacer clic en el botón de registro.
La aplicación falla y se cierra inesperadamente.
Resultado obtenido:

La aplicación se cierra inesperadamente cuando el campo DNI está vacío y se intenta enviar el formulario de registro.

Resultado esperado:

La aplicación debería validar que el campo DNI no esté vacío y, en caso de estarlo, mostrar un mensaje de error indicando que es obligatorio completar el campo DNI, sin provocar el cierre de la aplicación.

Prioridad: Crítica