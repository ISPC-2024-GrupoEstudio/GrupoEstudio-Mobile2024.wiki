>  **Documentación de Políticas de Seguridad implementadas en el  - Proyecto PetBoutique**


> * **Versión: 1.0**
> *  Fecha: 01-11-2024
***

### 1. Introducción
Este documento describe las políticas de seguridad aplicadas en el proyecto "PetBoutique", una aplicación móvil conectada a una API REST, diseñada para proteger datos de usuario y asegurar la integridad del sistema frente a amenazas comunes de seguridad. La aplicación incluye medidas de seguridad tanto en el frontend como en el backend, integrando estándares internacionales y buenas prácticas de ciberseguridad.

### 2. Tipos de Ataques Cibernéticos Potenciales y Medidas de Mitigación
###  2.1 Inyección SQL
##### Descripción del Ataque:
 La inyección SQL ocurre cuando un atacante inserta código SQL malicioso en una consulta, lo que le permitiría acceder, modificar o eliminar información en la base de datos. Este tipo de ataque es peligroso porque compromete la integridad y confidencialidad de los datos.
 
####  Medidas de Mitigación Implementadas:
**a) Sanitización de Entradas y Uso del ORM de Django**

##### Uso del ORM: 
En "PetBoutique", utilizamos el ORM (Object-Relational Mapping) de Django para interactuar con la base de datos en lugar de usar consultas SQL directas. El ORM permite realizar operaciones como crear, leer, actualizar y eliminar (CRUD) sin escribir SQL explícito. Esto no solo facilita el desarrollo, sino que también añade una capa de seguridad, ya que el ORM se encarga de construir las consultas SQL de forma segura, evitando que se puedan inyectar datos maliciosos en las consultas.
##### Ubicación en el Proyecto:
Esta práctica se implementa en los archivos de vistas (views.py) y en serializadores (serializers.py). En estos archivos, las operaciones CRUD interactúan con los modelos definidos en models.py, haciendo uso del ORM para todas las consultas a la base de datos.
Por ejemplo, en views.py, al listar o crear un producto, el ORM asegura que los datos obtenidos o insertados en la base de datos no incluyan instrucciones SQL maliciosas.
##### Función de Seguridad:
 Usar el ORM minimiza el riesgo de inyección SQL al construir automáticamente las consultas de forma segura, evitando que los datos del usuario se procesen como comandos SQL.

**b) Validación de Entrada en la API**

##### Descripción de la Validación: 
Además del uso del ORM, hemos implementado una validación exhaustiva en todos los puntos de entrada de datos en la API para asegurar que solo datos correctos y seguros ingresen al sistema. Esta validación revisa que los datos cumplan con el formato y contenido esperado antes de ser procesados o guardados en la base de datos.
##### Ubicación en el Proyecto:
Las validaciones de entrada están implementadas en serializers.py, donde se definen los requisitos específicos de cada campo. Los serializadores actúan como una primera línea de defensa al comprobar los datos que ingresan a la aplicación antes de cualquier interacción con la base de datos.
 En los serializadores también se implementan reglas para cada campo, asegurando que se cumplan ciertos criterios (como longitud, tipo de datos y formato). Esto previene que datos maliciosos lleguen a las consultas del ORM.
##### Función de Seguridad:
Esta validación garantiza que los datos enviados a través de la API sean apropiados y que no incluyan caracteres o patrones que puedan comprometer la seguridad del sistema.
![Screenshot 2024-11-06 233658](https://github.com/user-attachments/assets/b0791f44-2c77-4103-8fe6-a5ca73ac33a6)

###  2.2 Fuerza Bruta y Ataques de Contraseñas
##### Descripción del Ataque: 
Los ataques de fuerza bruta consisten en intentos repetidos de adivinar credenciales de acceso, lo que podría dar acceso no autorizado a cuentas de usuario si las contraseñas son débiles o si no hay mecanismos de control de intentos fallidos
##### Medidas de Mitigación Implementadas
Para prevenir ataques de fuerza bruta y proteger las credenciales de los usuarios, se han implementado varias medidas de seguridad tanto en el backend como en el frontend. A continuación, se describen cada una de estas implementaciones:
##### Implementación de Políticas de Seguridad en el Backend:
Política de Contraseñas Fuertes

###### Descripción: 
En el backend, las contraseñas de usuario deben cumplir con requisitos de complejidad para asegurar que sean seguras y difíciles de adivinar.
Requisitos de Contraseñas: 
###### La contraseña debe:
1. Tener una longitud mínima de 8 caracteres.
1. Contener al menos una letra mayúscula, una letra minúscula, un número y un carácter especial.
###### Ubicación en el Proyecto: 
Estos requisitos están configurados en el archivo de configuración de Django settings.py, donde se establecen validadores de contraseñas como MinimumLengthValidator, CommonPasswordValidator, y NumericPasswordValidator.
###### Función de Seguridad:
 Requerir contraseñas fuertes ayuda a reducir el riesgo de que las cuentas de usuario sean vulnerables a ataques de fuerza bruta.

##### Bloqueo Temporal tras Intentos Fallidos

###### Descripción: 
Para evitar intentos repetidos de acceso no autorizado, el backend implementa un mecanismo de bloqueo temporal que suspende la cuenta del usuario después de varios intentos fallidos de inicio de sesión.
###### Ubicación en el Proyecto: 
Esta lógica se maneja en las vistas de autenticación del backend, donde se lleva un registro de los intentos fallidos de acceso y se genera un tiempo de espera después de cierto número de intentos incorrectos.
###### Función de Seguridad: 
Limitar el número de intentos fallidos evita ataques de fuerza bruta al dificultar los intentos repetidos de acceso no autorizado.

##### Autenticación con JWT (JSON Web Tokens)

###### Descripción: 
En el backend se utiliza JSON Web Tokens (JWT) para manejar la autenticación de usuarios. Un token JWT se emite tras un inicio de sesión exitoso, permitiendo que el usuario acceda a la API sin enviar sus credenciales repetidamente.
##### Configuración de Expiración de Tokens:
1. Los tokens de acceso tienen una validez de 30 minutos.
1. Los tokens de refresco expiran después de 7 días y se rotan tras cada uso.
###### Ubicación en el Proyecto:
La configuración de JWT se encuentra en settings.py, donde se definen los tiempos de expiración y se habilita la lista negra (blacklist) de tokens para evitar el uso de tokens antiguos.
###### Función de Seguridad:
 Los tokens temporales limitan el tiempo en el que un usuario permanece autenticado, lo cual reduce el riesgo de que un atacante use un token comprometido durante mucho tiempo.
#### Implementación de Políticas de Seguridad en el Frontend
El frontend de "PetBoutique" también incluye varias medidas para fortalecer la seguridad de la autenticación, complementando las implementaciones del backend.
##### Validación de Complejidad de Contraseña en el Registro
###### Descripción: 
En la pantalla de registro, el frontend realiza validaciones para verificar que la contraseña cumpla con los requisitos mínimos de seguridad antes de enviarla al backend.
##### Ubicación en el Proyecto:
La validación se realiza en los formularios de la interfaz de usuario en los archivos .xml para el diseño y en el código Java que controla la lógica de registro.
Específicamente, en los controladores de la aplicación, se implementan comprobaciones para asegurar que la contraseña cumpla con los requisitos antes de enviarla.
##### Función de Seguridad: 
Validar la complejidad de la contraseña en el frontend permite que el usuario reciba retroalimentación en tiempo real sobre el cumplimiento de los requisitos, mejorando la experiencia del usuario y reduciendo la carga de validación en el backend.

##### Control de Intentos de Acceso
###### Descripción: 
Aunque el backend maneja el bloqueo temporal, el frontend puede mostrar mensajes al usuario después de un número limitado de intentos fallidos, informándole de un posible bloqueo.
###### Ubicación en el Proyecto:
Esta funcionalidad se maneja en la pantalla de inicio de sesión en el frontend, específicamente en los archivos Java que controlan la autenticación.
Se utiliza una variable en el controlador de inicio de sesión para contar los intentos fallidos y mostrar un mensaje adecuado.
###### Función de Seguridad: 
Mostrar un mensaje tras varios intentos fallidos ayuda a disuadir ataques y permite al usuario reconocer comportamientos sospechosos.
![image](https://github.com/user-attachments/assets/463c8172-3997-4782-afb5-19b5032afd44)

#### Almacenamiento Seguro de Tokens JWT
###### Descripción:
Después de un inicio de sesión exitoso, el token JWT emitido por el backend se almacena de forma segura en el dispositivo del usuario.
###### Ubicación en el Proyecto:
El token JWT se almacena en SharedPreferences con el modo privado o usando EncryptedSharedPreferences en Android para añadir una capa adicional de seguridad.
###### Función de Seguridad: 
Almacenar el token de manera segura evita el acceso no autorizado a la sesión de usuario y protege el token de acceso contra robos.

#### Gestión de Expiración de Tokens
###### Descripción: 
El frontend implementa una lógica para detectar cuándo un token ha caducado y redirigir al usuario a la pantalla de inicio de sesión si el token expira.
###### Ubicación en el Proyecto:
Esta lógica se implementa en los archivos Java que manejan las solicitudes de red en la aplicación. Antes de cada solicitud, se verifica si el token es válido y, si ha caducado, se redirige al usuario a la pantalla de inicio de sesión.
###### Función de Seguridad: 
Esta medida asegura que las sesiones activas estén limitadas a un tiempo definido, reduciendo la posibilidad de que una sesión caducada sea reutilizada.

### 2.3 Ataques Cross-Site Scripting (XSS)
Descripción del Ataque: 
En un ataque XSS, un atacante inserta scripts maliciosos en la aplicación que, al ejecutarse en el navegador del usuario, pueden acceder a cookies, tokens, información de sesión u otros datos sensibles. Este tipo de ataque es particularmente relevante en aplicaciones que permiten la entrada de datos de usuarios o que interactúan con componentes web.

##### Medidas de Mitigación Implementadas:
Para evitar ataques XSS, hemos implementado medidas de seguridad tanto en el frontend como en el backend, que se detallan a continuación.
##### Implementación de Seguridad en el Backend
###### Sanitización de Entradas: 
Todos los datos que ingresan a través de la API se sanitizan y validan en los serializadores y vistas de Django (serializers.py y views.py), eliminando secuencias de código malicioso antes de procesarlos.

###### Validación en Formularios: 
Las entradas de usuario en la API se validan para asegurar que solo contengan datos en el formato esperado, limitando riesgos de scripts inyectados.

##### Implementación de Seguridad en el Frontend
##### Sanitización en Formularios de Usuario: 
Los datos de usuario se validan y sanitizan en el frontend antes de enviarlos al backend, garantizando que no contengan secuencias de scripts maliciosos.
##### Restricción de WebViews: 
La aplicación móvil no usa WebViews ni componentes web que interpreten HTML o JavaScript, minimizando la exposición a XSS.
Manejo de Errores: Los mensajes de error no exponen detalles técnicos, previniendo que se usen para inyecciones de código.


###  2.4 Secuestro de Sesión (Session Hijacking)
El secuestro de sesión ocurre cuando un atacante intercepta la sesión activa de un usuario, obteniendo acceso no autorizado a su cuenta o datos personales.
##### Medidas de Mitigación Implementadas:

###### Tokens JWT con Expiración Rápida:
Función: Los tokens JWT utilizados para la autenticación en "PetBoutique" tienen un tiempo de expiración corto (30 minutos para tokens de acceso y 7 días para tokens de refresco), limitando el tiempo que un token robado puede ser utilizado por un atacante.
Ubicación en el Proyecto: La configuración de expiración se encuentra en el archivo settings.py del backend de Django, donde se definen los tiempos de vida de los tokens.
Beneficio de Seguridad: La expiración rápida reduce la ventana de oportunidad para explotar un token comprometido.
###### Blacklist de Tokens:
Función: Implementamos una lista negra (blacklist) para tokens de refresco, donde cada token de refresco se invalida tras ser utilizado. Esto asegura que un token de refresco usado previamente no pueda ser reutilizado por un atacante.
Ubicación en el Proyecto: La blacklist se gestiona con django-rest-framework-simplejwt, configurada en settings.py.
Beneficio de Seguridad: Previene el reuso de tokens expirados, incluso si un atacante los obtiene.

### 2.5 Intercepción de Tráfico (Man-in-the-Middle - MitM)
##### Descripción del Ataque:
 El ataque MitM ocurre cuando un atacante intercepta y potencialmente altera la comunicación entre el cliente (aplicación móvil) y el servidor (backend). Este tipo de ataque pone en riesgo la confidencialidad e integridad de los datos del usuario, especialmente durante la transmisión de credenciales de acceso u otros datos sensibles.
##### Medidas de Mitigación Implementadas en "PetBoutique"
### Uso de HTTPS y TLS 1.3:

Función: Toda la comunicación entre el cliente y el servidor se realiza mediante el protocolo HTTPS con TLS (Transport Layer Security) versión 1.3. Esto asegura que los datos estén cifrados durante el tránsito, protegiéndolos de intercepciones.
Ubicación en el Proyecto: La configuración de HTTPS se establece en el servidor de producción y debe estar en la configuración de despliegue del backend. En un entorno local de desarrollo, es posible que esto no esté activo si se utiliza tráfico HTTP para pruebas.
Beneficio de Seguridad: HTTPS con TLS cifra la comunicación, asegurando que solo las partes autenticadas puedan leer o modificar los datos transmitidos.

### Pinning de Certificados (en Planificación):
Función: Esta práctica obliga a la aplicación móvil a validar el certificado del servidor, asegurándose de que solo se acepten certificados de confianza previamente configurados. Aunque este método se encuentra en consideración para futuras versiones, sería implementado en el archivo network_security_config.xml del frontend de Android.
Beneficio de Seguridad: El pinning evita la suplantación de servidores, impidiendo que la aplicación se conecte a servidores falsificados, incluso si el atacante logra instalar un certificado no autorizado en la red.

###  2.6 Ingeniería Social y Phishing
Los ataques de ingeniería social y phishing buscan engañar al usuario para que proporcione información sensible, como credenciales de acceso, a través de métodos fraudulentos o engañosos.
###### Medidas de Mitigación Implementadas:
* Mensajes de Error Claros:
* Función: 
Se han diseñado mensajes de error específicos en el frontend para que los usuarios puedan distinguir entre errores legítimos de inicio de sesión y situaciones sospechosas.
Estado: Implementado.

* Autenticación Segura:
Función: La autenticación con JWT proporciona un flujo seguro, dificultando la falsificación de sesiones o la interceptación de credenciales.
    Estado: Implementado.

###  2.7 Ataques de Denegación de Servicio (DoS)
* Descripción del Ataque: 
Los ataques DoS intentan abrumar el servidor con una gran cantidad de solicitudes falsas, impidiendo el acceso legítimo de los usuarios.
* Medidas de Mitigación Implementadas:
Limitación de Solicitudes por IP:

Función: Se han implementado restricciones en el backend para limitar la cantidad de solicitudes que una única IP puede realizar en un tiempo determinado. Esto reduce la probabilidad de que una sola fuente pueda sobrecargar el servidor.
Estado: Implementado.

* Monitoreo de Actividad:
Función: Se registra la actividad de acceso al servidor para detectar patrones de comportamiento anómalos o repetitivos que puedan indicar un intento de DoS.
Estado: Implementado.

### 3. Más Políticas de Seguridad en el Frontend
* 3.1 Control de Permisos en AndroidManifest.xml
Define permisos específicos para limitar el acceso de la aplicación solo a recursos necesarios, como red y almacenamiento.
* 3.2 Configuración de Seguridad de Red (network_security_config.xml)
Permite tráfico HTTP solo en entornos de prueba para reducir el riesgo de ataques MitM en producción.
* 3.3 Configuración de Copia de Seguridad y Extracción de Datos
Define reglas para respaldos y transferencias de datos, excluyendo información sensible.
* 3.4 Aislamiento de Actividades Sensibles
Configura actividades sensibles como las de autenticación en AndroidManifest.xml, limitando el acceso solo a componentes seguros.

### 4. Políticas de Seguridad en el Backend
* 4.1 Autenticación con JWT (JSON Web Tokens)
Tokens temporales se utilizan para la autenticación de usuarios, limitando el acceso y mitigando ataques de fuerza bruta y secuestro de sesión.
* 4.2 Control de CORS y Orígenes Permitidos
Define orígenes permitidos, mitigando ataques Cross-Origin y protegiendo el acceso externo.
* 4.3 Configuración de Tokens JWT
Tokens con expiración limitada y rotación de refresco para evitar el uso de tokens comprometidos.
* 4.4 Validación de Entrada y Gestión de Errores
Sanitiza datos de entrada para evitar inyecciones SQL y ataques XSS.
* 4.5 Protección de Datos en la Base de Datos
La configuración de conexión a MySQL asegura que no se expongan configuraciones inseguras.

### 5. Revisión y Gestión de Riesgos
Sistema de Gestión de Riesgos: Revision cada 6 meses.
Responsables: Equipo de Ciberseguridad y Desarrolladores.
Objetivo: Monitorear vulnerabilidades en autenticación y permisos.

### 6. Autenticación y Autorización
* 6.1 Implementación de Autenticación JWT
JWT fue elegido para la autenticación, protegiendo las sesiones activas contra accesos no autorizados.
* 6.2 Autorización Basada en Roles
Define permisos específicos para cada rol de usuario, protegiendo el acceso a funciones sensibles.

### 7. Políticas de Seguridad Basadas en Buenas Prácticas de Ciberseguridad
Cumplimiento con normativas internacionales (ISO/IEC 27001 y 27002) y estándares como OWASP Mobile Top 10, abordando amenazas comunes.

### 8. Implementación de Contraseñas
#### 8.1 Almacenamiento Seguro:
##### Hashing y Salting: 
Las contraseñas se almacenan en la base de datos utilizando técnicas de hashing con sal para aumentar la seguridad.
##### Algoritmo Utilizado: 
Django usa PBKDF2 con SHA-256 para el hash de contraseñas, protegiendo contra ataques de diccionario y fuerza bruta.

#### 8.2 Validación de Complejidad
 ##### Requisitos:
* Longitud mínima de 8 caracteres.
_Incluye al menos una letra mayúscula, una letra minúscula, un número y un carácter especial._
* Coincidencia entre los campos de contraseña y confirmación.
##### Descripción: 
Las contraseñas que no cumplen con estos requisitos son rechazadas antes de registrarse.
#### 8.3 Gestión de Contraseñas
##### Cierre de Sesión Automático: 
Las sesiones se cierran automáticamente tras un periodo de inactividad.
##### Política de Contraseñas: 
En la creación de la cuenta, los usuarios deben cumplir con la política de complejidad para garantizar una contraseña fuerte y segura.

### 9. Relación con Casos de Prueba de Seguridad
###  TC006 - Registro de Usuario con datos inválidos
**Relación con la Seguridad**

**Prevención de Inyecciones y Datos No Sanitizados:**
-La entrada de datos incorrectos, como nombres o apellidos que consisten en números o campos de DNI y correos con tipos incorrectos, puede ser una puerta de entrada para ataques como la inyección de SQL o intentos de XSS.
-Al validar estos datos en el registro, el sistema asegura que solo información esperada (por ejemplo, nombres en letras, correos válidos) ingrese a la base de datos, reduciendo la posibilidad de que se envíen datos maliciosos.

**Validación de Entradas para Evitar Errores en la Base de Datos:**
 **La integridad de los datos es fundamental para la seguridad del sistema**. Permitir que se registren datos inválidos podría llevar a problemas de integridad en la base de datos, facilitando el almacenamiento de datos corruptos.
-Al asegurar que solo datos bien formateados se almacenan, el sistema previene problemas que podrían ser aprovechados por atacantes para manipular el sistema o corromper la base de datos.

-Protección contra Pruebas de Fuerza Bruta y Creación de Cuentas Masivas:
-Validar las entradas en el registro también impide que bots o atacantes creen cuentas falsas utilizando datos mal formateados, protegiendo al sistema de ataques de fuerza bruta en el proceso de creación de cuentas.
-_Esta medida también ayuda a mantener la integridad del sistema al no permitir la creación masiva de cuentas que pudieran saturar el sistema o servir como base para otros ataques._

**Mensajes de Error Específicos y Claros:**
-Mostrar mensajes de error específicos para cada tipo de entrada inválida es esencial en ciberseguridad, ya que no se revela información innecesaria que podría ser utilizada por un atacante para entender cómo funciona el sistema.
-Esto también ayuda a mejorar la experiencia de usuario, asegurando que solo los usuarios legítimos y bien intencionados reciban la información necesaria para corregir errores, sin dar detalles que puedan ayudar a atacantes.

**Importancia del Caso de Prueba para la Seguridad**

**El caso de prueba (TC006) es crítico** para la **seguridad **y se alinea con las políticas de validación de entrada y sanitización de datos. Con esta prueba, se garantiza que:

* Solo datos válidos ingresen en la base de datos.
* Se minimicen riesgos de ataques relacionados con la inyección de código o datos corruptos.
* Se preserve la integridad del sistema al no permitir información incompleta o incorrecta.
* El sistema mantenga una postura segura y profesional, evitando el almacenamiento de datos maliciosos.
1. Autenticación y Protección de Acceso
Política: Autenticación con JWT y expiración de tokens.
Casos de Prueba:
TC024: Autenticación JWT.
TC032: Expiración de Tokens JWT.
1. Control de Contraseñas
Política: Contraseñas fuertes y límite de reintentos.
Casos de Prueba:
TC033: Complejidad de contraseñas.
TC034: Reintentos limitados de inicio de sesión.
1. Protección de Datos Personales
Política: Protección y cifrado de datos.
Casos de Prueba:
TC018: Protección de datos personales.
TC019: Cifrado de datos en proceso de pago.
1. Control de Acceso Basado en Roles
Política: Autorización según roles.
Casos de Prueba:
TC031: Acceso a funcionalidades por roles.
1. Gestión de Sesiones y Expiración
Política: Expiración de sesión.
Casos de Prueba:
TC030: Cierre de sesión automático tras inactividad.
1. Prevención de Ataques de Fuerza Bruta
Política: Limitar intentos de login.
Casos de Prueba:
TC028: Bloqueo de cuenta tras intentos fallidos.



### 10. Responsabilidades y Revisión de Políticas
Las políticas de seguridad serán revisadas cada 6 meses o tras incidentes de seguridad, y serán actualizadas conforme a nuevas normativas y mejores prácticas.

### 11. Contacto y Referencias
## Email: security@petboutique.com
## Teléfono de Emergencia: +1 (555) 555-0123
### Portal de Soporte:
### Referencias
### ISO/IEC 27001 y ISO/IEC 27002: Normas para controles de seguridad y gestión de riesgos.



***
