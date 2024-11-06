# Plan de Seguridad Detallado para PetBoutique

Este plan de seguridad tiene como objetivo proteger la aplicación móvil PetBoutique
contra diversas amenazas y vulnerabilidades, asegurando la integridad, confidencialidad y
disponibilidad de los datos de los usuarios. El enfoque está basado en la implementación
de políticas y controles de seguridad conforme a las mejores prácticas establecidas por las
normas ISO/IEC 27001:2023 y ISO/IEC 27002:2023.

**1. Identificación de Vulnerabilidades y Amenazas**
La primera etapa en el diseño de un plan de seguridad es la identificación de los riesgos
potenciales que pueden comprometer la seguridad de la aplicación. Entre las amenazas
más comunes para Pet Boutique, se encuentran:

*  Ataques de fuerza bruta: Intentos repetidos de adivinar credenciales.
*  Inyección de SQL: Manipulación de consultas a la base de datos para obtener acceso o modificar información.
* Denegación de servicio (DoS): Saturación de los recursos del sistema para impedir su funcionamiento.
* Phishing: Engaños para que los usuarios proporcionen sus credenciales.
* Malware y Ransomware: Infección con software malicioso que roba datos o pide rescate por archivos cifrados.

1.1. Evaluación de Riesgos
Es importante realizar una evaluación continua de los riesgos a los que está expuesta la
aplicación. Para ello se recomienda el uso de matrices de riesgo, priorizando aquellos con
mayor impacto y probabilidad de ocurrencia.

**2. Políticas de Seguridad a Implementar**

_2.1. Autenticación y Control de Acceso_

Política: Implementar autenticación multifactor (MFA) para el acceso a la aplicación y al
backend. Las contraseñas deben cumplir con requisitos mínimos de complejidad, y se
deben emplear tokens seguros para la autenticación de usuarios.
Vulnerabilidades/Prevención: Ataques de fuerza bruta y robo de credenciales. La
autenticación multifactor añade una capa adicional de protección. Se utilizarán medidas
como bloqueos temporales tras varios intentos fallidos e implementación de CAPTCHA.

_2.2. Encriptación de Datos_

Política: Toda la comunicación entre el cliente y el servidor debe estar protegida mediante
HTTPS (SSL/TLS). Además, los datos sensibles deben encriptarse tanto en tránsito como en
reposo, utilizando algoritmos robustos como AES-256 para los datos almacenados y TLS
para la transmisión.
Vulnerabilidades/Prevención: Intercepción de datos y acceso no autorizado. La
encriptación protege los datos de ser interceptados o accedidos sin autorización.

_2.3. Seguridad en la API_

Política: Aplicar autenticación y autorización en las APIs mediante el uso de tokens JWT o
Auth0, validando todas las entradas del usuario antes de procesarlas.
Vulnerabilidades/Prevención: Acceso no autorizado e inyecciones SQL. La validación de las
entradas y el uso de tokens seguros previenen ataques de inyección y accesos
malintencionados a la API.

_2.4. Gestión de Sesiones_

Política: Implementar políticas de caducidad de sesión y manejar los tokens de sesión de
forma segura, asegurando su expiración y revocación en caso de actividad sospechosa.
Vulnerabilidades/Prevención: Secuestro de sesión. Los tokens expiran automáticamente
tras un periodo de inactividad o uso indebido, minimizando el riesgo de sesiones
comprometidas.

_2.5. Protección contra Malware y Código Malicioso_

Política: Realizar análisis de seguridad continuos en el código fuente y en las dependencias
de terceros para detectar y prevenir la inclusión de código malicioso.
Vulnerabilidades/Prevención: Inyecciones y ejecución remota de código. Los análisis de
código permiten detectar vulnerabilidades antes de que se conviertan en problemas
críticos.

_2.6. Control de Acceso Físico_

Política: Asegurar los dispositivos de desarrollo y producción mediante controles físicos,
como el uso de contraseñas seguras, bloqueo automático y acceso restringido a áreas
críticas.
Vulnerabilidades/Prevención: Acceso físico no autorizado. Los controles físicos protegen
contra accesos no autorizados a dispositivos que contienen datos sensibles.

_2.7. Pruebas de Seguridad y Respuesta a Incidentes_

Política: Implementar pruebas de seguridad regulares (penetración, análisis de
vulnerabilidades) y disponer de un plan de respuesta a incidentes que incluya protocolos
de detección, respuesta y mitigación de ataques.
Vulnerabilidades/Prevención: Fugas de datos y ataques. Las pruebas regulares permiten
identificar debilidades y el plan de respuesta garantiza una actuación rápida ante
incidentes.

**3. Integración de Ciberseguridad con Testing**

_3.1. Testing de Seguridad_

Política: Incorporar pruebas de seguridad en todas las etapas del ciclo de desarrollo, desde
el diseño hasta el despliegue. Se deben realizar pruebas de penetración y análisis de
vulnerabilidades regularmente.
Vulnerabilidades/Prevención: Vulnerabilidades no detectadas. Las pruebas de seguridad
garantizan que las posibles brechas se identifiquen antes de que la aplicación sea puesta
en producción.

_3.2. Testing de Autenticación y Control de Acceso_

Política: Verificar la robustez de los mecanismos de autenticación y control de acceso,
mediante simulaciones de ataques como fuerza bruta y suplantación de identidad.
Vulnerabilidades/Prevención: Fallos en autenticación. Las pruebas aseguran que los
mecanismos de autenticación sean lo suficientemente robustos para prevenir ataques.

_3.3. Testing de APIs_

Política: Realizar pruebas específicas de seguridad para las APIs, verificando la correcta
implementación de los controles de acceso y la validación de las entradas.
Vulnerabilidades/Prevención: Exposición de datos. Las pruebas garantizan que las APIs no
expongan información sensible ni sean vulnerables a ataques comunes como inyecciones
SQL.

_3.4. Testing de Encriptación_

Política: Validar que los datos sensibles están encriptados tanto en tránsito como en
reposo, mediante pruebas que simulen ataques de interceptación.
Vulnerabilidades/Prevención: Datos expuestos. Las pruebas verifican que la encriptación
está adecuadamente implementada, asegurando la protección de la información sensible.

**4. Basado en la Norma Internacional ISO/IEC 27001:2023**

_4.1. Operación de los Sistemas (Apartado 8)_

Política: Establecer controles operacionales que aseguren que los sistemas se gestionen y
operen de acuerdo con las políticas de seguridad definidas.

Vulnerabilidades/Prevención: Cambios no autorizados o inseguros. Los controles
operacionales garantizan que cualquier cambio se realice conforme a las políticas
establecidas.

_4.2. Evaluación del Desempeño (Apartado 9)_

Política: Realizar auditorías regulares para evaluar la efectividad de los controles de
seguridad implementados, asegurando su eficacia continua.
Vulnerabilidades/Prevención: Controles ineficaces. Las evaluaciones periódicas aseguran
que las medidas de seguridad se mantengan actualizadas y efectivas frente a nuevas
amenazas.

**5. Autenticación: Comparativa entre Auth0 o JWT**

_5.1. Implementación de Auth0_

Política: Auth0 es una solución de autenticación y autorización en la nube que ofrece
características avanzadas como MFA y detección de anomalías. Su implementación es
rápida y robusta para aplicaciones móviles que requieren alta escalabilidad.
Vulnerabilidades/Prevención: Autenticación y autorización segura y escalable.

_5.2. Implementación de JWT_

Política: JWT permite una gestión más personalizada del proceso de autenticación,
ofreciendo control total sobre la implementación, pero con mayores necesidades de
mantenimiento. Es ideal para gestionar sesiones seguras en aplicaciones que requieren
autenticación descentralizada.
Vulnerabilidades/Prevención: Control sobre el manejo de tokens y sesiones.

_5.3. Elección Recomendada: JWT_

Razones: JWT ofrece mayor control y personalización en la gestión de la autenticación y las sesiones, sin depender de un proveedor externo. Es ideal para proyectos que requieren flexibilidad, independencia y una integración más profunda con el backend.
Vulnerabilidades/Prevención: Al implementar JWT, se deben gestionar adecuadamente los tokens y asegurarse de aplicar mecanismos de protección como la expiración y renovación de tokens para evitar problemas de seguridad.

_5.4. Recomendaciones para Implementación_

Autenticación con Auth0: Utilizar Auth0 para la autenticación en la aplicación móvil y
configurar el backend para validar tokens JWT proporcionados por Auth0. Implementar
MFA y otras características avanzadas para garantizar la protección de los datos de
usuario.

**6. Monitoreo y Auditoría**

_6.1. Registro de Actividades y Auditoría_

Política: Registrar todas las actividades críticas de los usuarios y eventos de seguridad,
incluyendo accesos, cambios de configuración y transacciones importantes. Utilizar
herramientas de análisis de seguridad para identificar comportamientos inusuales o
potencialmente maliciosos.
Vulnerabilidades/Prevención: Detección tardía de incidentes. Los registros detallados y el
análisis continuo permiten detectar y responder rápidamente a actividades sospechosas.

_6.2. Revisión y Reporte_

Política: Realizar revisiones periódicas de los registros de seguridad y generar informes de
auditoría para evaluar la efectividad de los controles y políticas de seguridad
implementados.
Vulnerabilidades/Prevención: Detección de brechas en la seguridad. Las revisiones y
auditorías periódicas aseguran que cualquier debilidad en la seguridad sea identificada y
corregida a tiempo.

**7. Protección Contra Vulnerabilidades Conocidas**

_7.1. Actualización y Parches de Seguridad_

Política: Mantener todas las librerías y dependencias actualizadas a sus versiones más
recientes, aplicando parches de seguridad y actualizaciones recomendadas.
Vulnerabilidades/Prevención: Vulnerabilidades conocidas en librerías y frameworks. La
actualización regular y el monitoreo de vulnerabilidades aseguran que las dependencias
no sean un punto débil en la seguridad de la aplicación.

_7.2. Gestión de Configuración Segura_

Política: Asegurar que la aplicación y los servidores estén configurados de manera segura
desde el inicio, evitando configuraciones predeterminadas inseguras. Revisar y ajustar
configuraciones de seguridad periódicamente.
Vulnerabilidades/Prevención: Configuraciones inseguras. Las configuraciones seguras por
defecto y revisiones periódicas evitan debilidades en la configuración que puedan ser
explotadas.

_7.3. Seguridad en el Ciclo de Vida del Desarrollo_

Política: Incorporar prácticas de seguridad desde el inicio del ciclo de desarrollo, como el
análisis estático de código y revisiones de seguridad en el diseño. Realizar pruebas de
seguridad y escaneos en el entorno de despliegue.
Vulnerabilidades/Prevención: Errores en el desarrollo y despliegue. Integrar seguridad en
el ciclo de vida del desarrollo reduce la probabilidad de introducir vulnerabilidades en la
aplicación.

_7.4. Gestión de Accesos y Permisos_

Política: Aplicar el principio de menor privilegio para asegurar que los usuarios y servicios
tengan solo los permisos necesarios para realizar sus funciones. Revisar y ajustar permisos
periódicamente.
Vulnerabilidades/Prevención: Acceso excesivo y privilegios innecesarios. Aplicar el
principio de menor privilegio minimiza el riesgo de accesos no autorizados y mal uso de
permisos.

**8. Respaldo y Recuperación**

_8.1. Plan de Recuperación ante Desastres_

Política: Establecer y documentar procedimientos para la recuperación de la aplicación en
caso de desastres, como pérdida de datos o fallos críticos. Realizar pruebas regulares del
plan de recuperación.
Vulnerabilidades/Prevención: Interrupciones graves y pérdida de datos. Un plan de
recuperación sólido asegura la continuidad del servicio y la recuperación rápida en
situaciones de desastre.

**9. Integración de Seguridad en el Proceso de Desarrollo Ágil**

_9.1. Seguridad en Metodologías Ágiles_

Política: Incorporar revisiones de seguridad y pruebas en cada iteración del desarrollo ágil,
asegurando que las vulnerabilidades sean identificadas y corregidas durante el desarrollo.
Vulnerabilidades/Prevención: Incorporación tardía de seguridad. Integrar seguridad en el
proceso ágil asegura que los problemas se detecten y aborden de manera continua, en
lugar de al final del ciclo de desarrollo.


***

# Política de Seguridad para PetBoutique

**1. Introducción**

La aplicación PetBoutique maneja datos sensibles de usuarios y productos, requiriendo una política de seguridad robusta.
Se desarrolla esta política para establecer las bases de la protección de información y activos de la aplicación.
Se garantiza la integridad, confidencialidad y disponibilidad de los datos, cumpliendo con prácticas de seguridad y regulaciones vigentes.

**2. Alcance**

Esta política se aplica a todos los empleados, contratistas, proveedores y usuarios que interactúan con la
aplicación PetBoutique, así como a los sistemas y datos asociados a la misma.
Se aplican las directrices de esta política de seguridad a todos los actores y activos involucrados y se asegura que todos cumplan con las medidas de seguridad al interactuar con la aplicación y sus datos.


**3. Objetivos de Seguridad**

- La información manejada por PetBoutique es crítica y debe protegerse de accesos no autorizados, manipulaciones y falta de disponibilidad.
- Se definen objetivos de seguridad específicos: confidencialidad, integridad y disponibilidad.
- La información queda protegida de manera que solo el personal autorizado tenga acceso (confidencialidad), los datos no se modifiquen sin autorización (integridad) y estén disponibles cuando se necesiten (disponibilidad).

**4. Autenticación y Control de Acceso**

* Autenticación Multifactor (MFA): Se implementará MFA para acceder a la
aplicación y al backend, utilizando una combinación de contraseñas y métodos de
autenticación adicionales como SMS o aplicaciones de autenticación.

  Riesgo asociado: Accesos no autorizados y compromisos de cuentas.

 Frecuencia de revisión: Revisar cada seis meses la efectividad de la autenticación multifactor y la seguridad de las contraseñas.

 Responsable: Equipo de desarrollo y equipo de ciberseguridad.

 Medidas de mitigación: Implementar auditorías de inicio de sesión y asegurar que el proceso de recuperación de cuentas sea seguro.com

* Contraseñas: Las contraseñas deben tener un mínimo de 8 caracteres, un máximo
de 20 caracteres e incluir una combinación de letras mayúsculas, minúsculas,
números y caracteres especiales. Las contraseñas deben cambiarse cada 365 días y
no se permitirá el uso de contraseñas anteriores.
  
* Gestión de Sesiones: Las sesiones deben expirar automáticamente tras 15 minutos
de inactividad y los tokens de sesión deben ser gestionados de manera segura para
evitar secuestros de sesión.

Riesgo asociado: Secuestro de sesiones por tokens expuestos o caducados.

Frecuencia de revisión: Revisar trimestralmente la seguridad de los tokens de sesión.

Responsable: Equipo de desarrollo.

Medidas de mitigación: Establecer límites para la duración de las sesiones, implementar la invalidación automática de tokens caducados.

**5. Encriptación de Datos**

* Encriptación en Tránsito: Toda la comunicación entre la aplicación y el servidor se
protegerá mediante HTTPS (SSL/TLS) para garantizar la confidencialidad e
integridad de los datos transmitidos.
* Encriptación en Reposo: Los datos sensibles almacenados en la base de datos
deben ser encriptados utilizando algoritmos robustos como AES-256.

Riesgo asociado: Robo de datos sensibles durante la transmisión o almacenamiento.

Frecuencia de revisión: Semestralmente para revisar las políticas de encriptación, asegurar que el cifrado esté al día con las mejores prácticas.

Responsable: Administradores de la base de datos y el equipo de infraestructura.

Medidas de mitigación: Revisión continua del uso de SSL/TLS para comunicaciones y la actualización de algoritmos de cifrado.

**6. Seguridad en la API**

* Autenticación y Autorización: Se utilizarán tokens JWT o Auth0 para autenticar y
autorizar solicitudes a las APIs. Las APIs deben validar todas las entradas del
usuario para prevenir inyecciones y otros ataques.
* Controles de Acceso: Solo los usuarios y servicios autorizados tendrán acceso a las
APIs, y se implementarán controles para evitar accesos no autorizados.

Riesgo asociado: Accesos no autorizados o exposición de datos mediante vulnerabilidades en la API.

Frecuencia de revisión: Trimestralmente, y realizar pruebas de penetración anualmente.

Responsable: Equipo de backend y seguridad.

Medidas de mitigación: Validación estricta de entradas de usuario y uso de tokens JWT actualizados.

**7. Protección Contra Malware y Código Malicioso**

* Análisis de Código: Se realizarán análisis de seguridad continuos en el código
fuente y en las dependencias para detectar y prevenir la inclusión de código
malicioso.
* Actualizaciones de Seguridad: Todas las librerías y dependencias deben
mantenerse actualizadas a sus versiones más recientes, aplicando parches de
seguridad recomendados.

Riesgo asociado: Inyección de código malicioso o dependencias vulnerables.

Frecuencia de revisión: Continuo, con revisiones semanales automatizadas de dependencias y bibliotecas.

Responsable: Desarrolladores y equipo de seguridad.

Medidas de mitigación: Implementar herramientas de análisis estático y dinámico de código.

8. Control de Acceso Físico

* Seguridad de Dispositivos: Los dispositivos de desarrollo y producción deben estar
protegidos mediante contraseñas seguras y acceso restringido a áreas críticas.
* Gestión de Accesos: El acceso físico a los sistemas y datos críticos debe estar
restringido a personal autorizado únicamente.

Riesgo asociado: Acceso no autorizado a dispositivos críticos.

Frecuencia de revisión: Anualmente.

Responsable: Equipo de infraestructura.

Medidas de mitigación: Asegurar que solo personal autorizado tenga acceso a sistemas críticos y dispositivos protegidos.

**9. Pruebas de Seguridad y Respuesta a Incidentes**

* Pruebas de Seguridad: Se deben realizar pruebas de penetración y análisis de
vulnerabilidades regularmente para identificar y corregir posibles debilidades en la
aplicación.
* Plan de Respuesta a Incidentes: Debe existir un plan documentado para la
detección, respuesta y mitigación de incidentes de seguridad, con procedimientos
claros para manejar y reportar incidentes.

Riesgo asociado: Vulnerabilidades no descubiertas o retraso en la respuesta a incidentes.

Frecuencia de revisión: Pruebas de penetración semestrales, y revisión anual del plan de respuesta a incidentes.

Responsable: Equipo de ciberseguridad.

Medidas de mitigación: Documentar todos los incidentes de seguridad y mejorar continuamente los protocolos de respuesta.

**10. Protección Contra Vulnerabilidades Conocidas**

* Gestión de Vulnerabilidades: Las vulnerabilidades conocidas deben ser
gestionadas mediante la aplicación de parches y actualizaciones de seguridad de
manera oportuna.
* Configuraciones Seguras: La aplicación y los servidores deben estar configurados
de manera segura desde el inicio, revisando y ajustando configuraciones
periódicamente.

Riesgo asociado: Explotación de vulnerabilidades no corregidas.

Frecuencia de revisión: Revisar las configuraciones cada seis meses y aplicar parches en cuanto estén disponibles.

Responsable: Equipo de desarrollo y equipo de operaciones.

Medidas de mitigación: Implementar un proceso de gestión de parches eficiente y revisar las configuraciones regularmente

**11. Respaldo y Recuperación**

* Plan de Recuperación: Debe existir un plan documentado para la recuperación de
datos y sistemas en caso de desastres, con pruebas regulares del plan de
recuperación para asegurar su eficacia.
* Copias de Seguridad: Se deben realizar copias de seguridad periódicas de los datos
críticos, almacenándolas en un entorno seguro y accesible solo por personal
autorizado.

Riesgo asociado: Pérdida de datos críticos o inactividad prolongada tras un desastre.

Frecuencia de revisión: Anualmente, con pruebas de recuperación semestrales.

Responsable: Administradores de la base de datos y equipo de infraestructura.

Medidas de mitigación: Mantener copias de seguridad en ubicaciones seguras y pruebas regulares del plan de recuperación.

**12. Integración de Seguridad en el Proceso de Desarrollo Ágil**

*Seguridad en el Desarrollo Ágil: La seguridad debe ser incorporada en cada
iteración del desarrollo ágil, realizando revisiones y pruebas de seguridad
continuas durante todo el ciclo de vida del desarrollo.

Riesgo asociado: Introducción de vulnerabilidades durante el desarrollo rápido.

Frecuencia de revisión: Revisiones de seguridad en cada iteración del sprint.

Responsable: Equipo de desarrollo y equipo de seguridad.

Medidas de mitigación: Realizar pruebas de seguridad en cada ciclo de desarrollo.

**13. Protección de Derechos del Usuario**

* Derecho al Olvido: Los usuarios tienen el derecho de solicitar la eliminación de sus
datos personales de la base de datos de PetBoutique. El proceso para la
eliminación de datos será implementado y gestionado de manera eficiente.
* Botón de Arrepentimiento: Los usuarios deberán tener la opción de cancelar o
revertir acciones significativas realizadas en la aplicación, como la eliminación de
una cuenta, durante un período de tiempo razonable.

Riesgo asociado: Cumplimiento deficiente con regulaciones de protección de datos.

Frecuencia de revisión: Revisar anualmente para asegurar el cumplimiento normativo.

Responsable: Equipo legal y de privacidad.

Medidas de mitigación: Implementar procesos claros para la eliminación de datos y acciones de cancelación.

**14. Cumplimiento Legal y Normativo**

* Regulaciones Aplicables: PetBoutique debe cumplir con todas las regulaciones y
normativas locales e internacionales relevantes para la protección de datos y
seguridad de la información.
* Revisiones Periódicas: La política de seguridad será revisada y actualizada
periódicamente para asegurar su adecuación y cumplimiento con los cambios en
las regulaciones y mejores prácticas.

Riesgo asociado: Sanciones por incumplimiento de regulaciones.

Frecuencia de revisión: Revisión anual o cuando haya actualizaciones significativas en las leyes.

Responsable: Equipo legal.

Medidas de mitigación: Mantener al día los cambios normativos y adaptar las políticas en consecuencia.

**15. Autorización Dinámica**

* Control de Acceso en Funcionalidades de Menú: El sistema controlará dinámicamente el acceso a las distintas opciones del menú según el estado de autenticación del usuario. Los usuarios autenticados tendrán acceso a funciones y datos específicos según sus permisos, mientras que los usuarios no autenticados verán opciones limitadas. Esto ayuda a proteger funciones y datos sensibles de accesos no autorizados.

Riesgo asociado:  Exposición de funcionalidades sensibles o confidenciales a usuarios no autenticados.

Frecuencia de revisión: Trimestralmente, revisando y ajustando las políticas de autorización del menú para garantizar que solo los usuarios autorizados tengan acceso a las opciones adecuadas.

Responsable: Equipo de desarrollo y ciberseguridad.

Medidas de mitigación: : Configurar reglas de visibilidad del menú en función del estado de autenticación y rol del usuario, y auditar periódicamente los accesos a las distintas opciones del menú.

***

# Diseño de Autenticación con JWT para aplicación Pet Boutique

JSON Web Token (JWT) es una tecnología abierta estándar (RFC 7519) que permite la transmisión de información entre dos partes de manera segura. A continuación, se fundamenta la elección de JWT y cómo se llevará a cabo su implementación en el proyecto en desarrollo.

**1. Fundamentación de elección**

* Seguridad Basada en Tokens: Con JWT, la autenticación se basa en tokens que contienen toda la información necesaria para validar al usuario, lo que permite evitar la necesidad de almacenar sesiones en el servidor.

* Autenticación sin Estado (Stateless): JWT permite autenticación sin estado, lo que significa que no es necesario mantener información del usuario en el servidor, facilitando la escalabilidad de la aplicación.

* Eficiencia y Rendimiento: Al ser compacto y ligero, JWT se puede enviar fácilmente en las cabeceras HTTP, lo que lo convierte en una solución eficiente para la autenticación en aplicaciones móviles y APIs.

* Integración Simplificada: Auth0 facilita la integración con aplicaciones móviles y
sistemas backend a través de una variedad de herramientas y soporte técnico,
reduciendo el tiempo de implementación.

* Versatilidad: JWT se puede utilizar para la autenticación en varios sistemas, incluyendo backend y frontend, permitiendo manejar permisos y roles de usuario de manera flexible.


*Interoperabilidad: JWT es un estándar ampliamente soportado por múltiples plataformas y lenguajes de programación, facilitando su integración con Django (backend) y Android (frontend) de manera fluida.

* Facilidad de Implementación: Configurar y gestionar la autenticación con JWT es relativamente simple, con una amplia documentación y soporte técnico disponible. También permite un control directo sobre la lógica de autenticación.

* Menor Dependencia Externa: A diferencia de servicios como Auth0, con JWT no es necesario depender de servicios externos, lo que otorga mayor control y flexibilidad en el manejo de la autenticación.

**2. Implementación**

_2.1. Configuración del Backend (Django y MySQL)_

* Generación de Tokens: Configuraremos el backend en Django utilizando bibliotecas como django-rest-framework-simplejwt para generar tokens JWT cuando los usuarios inicien sesión.

* Almacenamiento Seguro: El servidor generará un JWT para los usuarios autenticados, firmándolo con una clave secreta que estará protegida en el backend.

* Validación de Tokens: El backend verificará el JWT recibido en cada solicitud del cliente para validar la identidad del usuario antes de conceder acceso a los recursos protegidos.

* Manejo de Roles y Permisos: Los roles de usuario y los permisos se incluirán en el payload del JWT, permitiendo controlar el acceso a diferentes partes de la aplicación según los privilegios del usuario.

_2.2. Integración en la Aplicación Móvil_

* Autenticación en Android: Utilizaremos Retrofit para enviar las credenciales del usuario al backend y recibir el JWT en respuesta, almacenándolo de manera segura en el dispositivo (usando SharedPreferences o una solución más segura como EncryptedSharedPreferences).

* Autorización en API Requests: El JWT se incluirá en las cabeceras HTTP de cada solicitud a las APIs protegidas del backend, permitiendo el acceso solo a usuarios autenticados.

* Manejo de Sesiones: Aunque JWT es sin estado, implementaremos un mecanismo de refresco de tokens en el backend para que los usuarios puedan mantener sesiones activas sin necesidad de volver a iniciar sesión frecuentemente.

_2.3. Protección de Endpoints en Django_

* Autenticación de Usuarios: Protegemos los endpoints críticos de la API utilizando decoradores como @permission_classes([IsAuthenticated]) para asegurar que solo usuarios autenticados puedan acceder a los recursos.

* Renovación de Tokens: Implementamos la funcionalidad de refresh tokens, permitiendo que los usuarios obtengan un nuevo token sin necesidad de autenticarse nuevamente, siempre que su sesión no haya expirado.

***
# Relación entre Historias de Usuario y Políticas de Seguridad en el Proyecto

Este documento detalla la interrelación entre las historias de usuario del proyecto y las políticas de seguridad que se deben implementar. Además, identifica las políticas de seguridad que, aunque no sean solicitadas explícitamente por los usuarios, deben ser integradas como buenas prácticas profesionales de ciberseguridad.

## Historias de Usuario y Requerimientos de Seguridad

### 1. ID: #US01 Landing Page
**Rol:** Usuario.  
**Características:** Página de bienvenida visualmente atractiva y con fácil acceso a las funcionalidades principales.  
**Requerimiento de Seguridad:**  
- **Protección de datos del usuario al iniciar la aplicación:** Implementar medidas de seguridad que eviten la inyección de scripts maliciosos en la Landing Page.
- **Control de acceso:** La Landing Page debe permitir acceso público, pero si contiene algún elemento protegido, debe estar bajo autenticación.

**Política de Seguridad Relevante:**
- **Protección contra XSS (Cross-Site Scripting):** Filtrado y validación de entradas del usuario para prevenir ataques XSS.
- Objetivo Medible: Todas las entradas de texto deben ser sanitizadas y almacenadas de manera segura.
- Responsable: Equipo de Desarrollo.
- Frecuencia de Revisión: Mensual.

---

### 2. ID: #US02 Galería de Productos
**Rol:** Usuario de Aplicación Móvil.  
**Características:** Visualización de productos con detalles como imágenes, precios, y opción de añadir al carrito.  
**Requerimiento de Seguridad:**  
- **Transmisión segura de datos:** Los datos de la galería, incluyendo imágenes y precios, deben ser transferidos utilizando HTTPS para garantizar su integridad y evitar ataques de intermediarios.

**Política de Seguridad Relevante:**
- **Cifrado de comunicaciones (SSL/TLS):** Todo tráfico entre el cliente y el servidor debe estar cifrado con HTTPS.

- Objetivo Medible: Garantizar que el 100% del tráfico entre el cliente y el servidor esté cifrado mediante HTTPS.

- Responsable: DevOps y Equipo de Infraestructura.

- Frecuencia de Revisión: Monitoreo continuo y revisión trimestral.

---

### 3. ID: #US03 Carrito de Compras
**Rol:** Usuario de Aplicación Móvil.  
**Características:** Carrito de compras funcional, persistente, y sincronizado entre dispositivos.  
**Requerimiento de Seguridad:**  
- **Protección del carrito:** La información del carrito debe estar protegida y sincronizada únicamente para usuarios autenticados.
- **Control de autenticación:** No permitir que usuarios no autenticados gestionen el carrito.

**Política de Seguridad Relevante:**
- **Control de sesión y autenticación:** Uso de tokens de sesión o JWT (JSON Web Tokens) para autenticar usuarios y garantizar la seguridad en la sincronización del carrito.

- Objetivo Medible: Uso de tokens de sesión o JWT para autenticar y sincronizar el carrito exclusivamente para usuarios autenticados.

- Responsable: Equipo de Seguridad y Desarrollo Backend.

- Frecuencia de Revisión: Revisión bimestral de autenticación y sesiones.

---

### 4. ID: #US04 Contacto
**Rol:** Usuario de Aplicación Móvil.  
**Características:** Formulario de contacto para enviar mensajes a la tienda.  
**Requerimiento de Seguridad:**  
- **Protección de los datos personales:** Los datos enviados en el formulario de contacto (nombre, teléfono, email) deben ser cifrados y almacenados de forma segura.
- **Validación de datos de entrada:** Prevenir la inyección de código malicioso a través de los campos del formulario.

**Política de Seguridad Relevante:**
- **Cifrado de datos (en tránsito y en reposo):** Los datos del formulario deben estar protegidos con cifrado, tanto al ser enviados (HTTPS) como al ser almacenados.
- **Validación de entrada:** Filtrar y validar las entradas para evitar ataques de inyección.
- Objetivo Medible: Cifrar con HTTPS los datos enviados y almacenarlos con cifrado AES256.

- Responsable: Equipo de Desarrollo y Seguridad.

- Frecuencia de Revisión: Revisión semestral de políticas de cifrado.
---

### 5. ID: #US05 Registro
**Rol:** Usuario.  
**Características:** Registro de nuevos usuarios en la aplicación.  
**Requerimiento de Seguridad:**  
- **Cifrado de contraseñas:** Las contraseñas deben ser cifradas antes de almacenarse en la base de datos.
- **Validación y verificación de email:** Asegurarse de que los usuarios ingresan correos válidos y no utilizados previamente.

**Política de Seguridad Relevante:**
- **Almacenamiento seguro de contraseñas:** Las contraseñas deben ser almacenadas utilizando técnicas de hashing seguras como bcrypt o Argon2.
- **Verificación de email:** Implementar un proceso de verificación de email como medida adicional de seguridad.

- Objetivo Medible: Almacenar las contraseñas utilizando hashing seguro (p.ej., bcrypt o Argon2).

- Responsable: Equipo de Seguridad y Backend.

-Frecuencia de Revisión: Revisión anual del sistema de almacenamiento seguro de contraseñas 
---

### 6. ID: #US06 Login
**Rol:** Usuario de Aplicación Móvil.  
**Características:** Autenticación de usuarios registrados.  
**Requerimiento de Seguridad:**  
- **Protección de las credenciales:** Las credenciales de acceso (nombre de usuario y contraseña) deben estar protegidas y transmitidas de manera segura.
- **Prevención de ataques de fuerza bruta:** Implementar mecanismos de bloqueo temporal tras múltiples intentos fallidos de inicio de sesión.

**Política de Seguridad Relevante:**
- **Autenticación segura con tokens JWT:** Implementar autenticación basada en JWT para proteger el acceso a las funcionalidades de la aplicación.
- **Protección contra ataques de fuerza bruta:** Limitar intentos de inicio de sesión y enviar notificaciones ante intentos sospechosos.

- Objetivo Medible: Limitar los intentos de inicio de sesión a tres fallidos, bloqueando el acceso por 5 minutos.

- Responsable: Equipo de Seguridad y Desarrollo Backend.

- Frecuencia de Revisión: Revisar trimestral de la política de autenticación y protección contra fuerza bruta.

---

### 7. ID: #US07 Perfil de Usuario
**Rol:** Usuario.  
**Características:** Edición y visualización de datos personales en el perfil.  
**Requerimiento de Seguridad:**  
- **Protección de los datos personales:** Los datos almacenados en el perfil deben estar protegidos contra accesos no autorizados.
- **Autorización basada en roles:** Solo el usuario propietario del perfil debe poder editar o visualizar sus datos.

**Política de Seguridad Relevante:**
- **Cifrado de datos personales:** Los datos personales deben ser cifrados y accesibles solo para el usuario autenticado.
- **Control de acceso basado en roles:** Garantizar que solo el usuario autenticado pueda acceder a su información personal.

- Objetivo Medible: Asegurar que solo el usuario autenticado pueda acceder a su información mediante cifrado y validación de permisos.

- Responsable: Equipo de Seguridad.

- Frecuencia de Revisión: Revisión trimestral del control de acceso y cifrado de datos.

---

### 8. ID: #US08 Menú de Navegación
**Rol:** Usuario.  
**Características:** Navegación accesible a través de la aplicación.  
**Requerimiento de Seguridad:**  
- **Autorización de acceso:** Algunas opciones del menú deben estar accesibles solo para usuarios autenticados (ej., Perfil, Carrito).
- **Deshabilitación de opciones:** Opción de registro no disponible para usuarios autenticados.

**Política de Seguridad Relevante:**
- **Autorización dinámica:** Controlar el acceso a las diferentes opciones del menú según el estado de autenticación del usuario.

- Objetivo Medible: Restringir las opciones del menú para usuarios autenticados y deshabilitar opciones como "Registro" para usuarios ya autenticados.

- Responsable: Equipo de Desarrollo Frontend.

- Frecuencia de Revisión: Revisión bimestral del control de acceso dinámico

---

### 9. ID: #US06 Implementación de Seguridad JWT
**Rol:** Desarrollador Backend y Usuario de la Aplicación Móvil.  
**Características:** Gestión de la autenticación y autorización mediante tokens JWT.  
**Requerimiento de Seguridad:**  
- **Uso de JWT para autenticación:** El sistema debe emitir un token JWT después de un inicio de sesión exitoso y debe gestionar su caducidad, renovación y revocación.
- **Protección de recursos sensibles:** Solo los usuarios autenticados deben poder acceder a los recursos protegidos de la aplicación.

**Política de Seguridad Relevante:**
- **Autenticación segura con JWT:** Implementar control de acceso basado en tokens JWT para proteger los recursos sensibles.
- **Revocación de tokens:** Implementar revocación de tokens en caso de cierre de sesión o detección de un token comprometido

-Objetivo Medible: Implementar y monitorear la revocación de tokens en caso de cierre de sesión o detección de token comprometido.

- Responsable: Equipo de Seguridad y Backend.

- Frecuencia de Revisión: Revisión trimestral de la gestión y seguridad de tokens JWT.

 ***

# VIDEO  fundamentación y desarrollo de la autenticación

https://drive.google.com/drive/folders/1ZZz7ZCcD-PQTEVvvuXCKAngi-UngfEer
