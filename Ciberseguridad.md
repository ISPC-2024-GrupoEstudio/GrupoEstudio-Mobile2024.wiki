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

**5. Autenticación: Comparativa entre Auth0 y JWT**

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

_5.3. Elección Recomendada: Auth0_

Razones: Seguridad avanzada, facilidad de implementación y características adicionales
como autenticación multifactor y manejo de roles.
Vulnerabilidades/Prevención: Mejora de la seguridad general y simplificación del manejo
de autenticación.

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

La presente Política de Seguridad establece los principios y directrices para la protección
de la información y los activos de la aplicación PetBoutique. Su propósito es garantizar la
integridad, confidencialidad y disponibilidad de los datos, cumpliendo con las mejores
prácticas de seguridad y regulaciones aplicables.

**2. Alcance**

Esta política se aplica a todos los empleados, contratistas, proveedores y usuarios de la
aplicación PetBoutique, así como a los sistemas y datos asociados a la misma.


**3. Objetivos de Seguridad**

* Confidencialidad: Proteger la información para que solo las personas autorizadas tengan acceso a ella.
* Integridad: Asegurar que la información no sea alterada sin autorización.
* Disponibilidad: Garantizar que la información y los sistemas estén disponibles para los usuarios autorizados cuando se necesiten.

**4. Autenticación y Control de Acceso**

* Autenticación Multifactor (MFA): Se implementará MFA para acceder a la
aplicación y al backend, utilizando una combinación de contraseñas y métodos de
autenticación adicionales como SMS o aplicaciones de autenticación.
* Contraseñas: Las contraseñas deben tener un mínimo de 8 caracteres, un máximo
de 20 caracteres e incluir una combinación de letras mayúsculas, minúsculas,
números y caracteres especiales. Las contraseñas deben cambiarse cada 365 días y
no se permitirá el uso de contraseñas anteriores.
* Gestión de Sesiones: Las sesiones deben expirar automáticamente tras 15 minutos
de inactividad y los tokens de sesión deben ser gestionados de manera segura para
evitar secuestros de sesión.

**5. Encriptación de Datos**

* Encriptación en Tránsito: Toda la comunicación entre la aplicación y el servidor se
protegerá mediante HTTPS (SSL/TLS) para garantizar la confidencialidad e
integridad de los datos transmitidos.
* Encriptación en Reposo: Los datos sensibles almacenados en la base de datos
deben ser encriptados utilizando algoritmos robustos como AES-256.

**6. Seguridad en la API**

* Autenticación y Autorización: Se utilizarán tokens JWT o Auth0 para autenticar y
autorizar solicitudes a las APIs. Las APIs deben validar todas las entradas del
usuario para prevenir inyecciones y otros ataques.
* Controles de Acceso: Solo los usuarios y servicios autorizados tendrán acceso a las
APIs, y se implementarán controles para evitar accesos no autorizados.

**7. Protección Contra Malware y Código Malicioso**

* Análisis de Código: Se realizarán análisis de seguridad continuos en el código
fuente y en las dependencias para detectar y prevenir la inclusión de código
malicioso.
* Actualizaciones de Seguridad: Todas las librerías y dependencias deben
mantenerse actualizadas a sus versiones más recientes, aplicando parches de
seguridad recomendados.

8. Control de Acceso Físico

* Seguridad de Dispositivos: Los dispositivos de desarrollo y producción deben estar
protegidos mediante contraseñas seguras y acceso restringido a áreas críticas.
* Gestión de Accesos: El acceso físico a los sistemas y datos críticos debe estar
restringido a personal autorizado únicamente.

**9. Pruebas de Seguridad y Respuesta a Incidentes**

* Pruebas de Seguridad: Se deben realizar pruebas de penetración y análisis de
vulnerabilidades regularmente para identificar y corregir posibles debilidades en la
aplicación.
* Plan de Respuesta a Incidentes: Debe existir un plan documentado para la
detección, respuesta y mitigación de incidentes de seguridad, con procedimientos
claros para manejar y reportar incidentes.

**10. Protección Contra Vulnerabilidades Conocidas**

* Gestión de Vulnerabilidades: Las vulnerabilidades conocidas deben ser
gestionadas mediante la aplicación de parches y actualizaciones de seguridad de
manera oportuna.
* Configuraciones Seguras: La aplicación y los servidores deben estar configurados
de manera segura desde el inicio, revisando y ajustando configuraciones
periódicamente.

**11. Respaldo y Recuperación**

* Plan de Recuperación: Debe existir un plan documentado para la recuperación de
datos y sistemas en caso de desastres, con pruebas regulares del plan de
recuperación para asegurar su eficacia.
* Copias de Seguridad: Se deben realizar copias de seguridad periódicas de los datos
críticos, almacenándolas en un entorno seguro y accesible solo por personal
autorizado.

**12. Integración de Seguridad en el Proceso de Desarrollo Ágil**

*Seguridad en el Desarrollo Ágil: La seguridad debe ser incorporada en cada
iteración del desarrollo ágil, realizando revisiones y pruebas de seguridad
continuas durante todo el ciclo de vida del desarrollo.

**13. Protección de Derechos del Usuario**

* Derecho al Olvido: Los usuarios tienen el derecho de solicitar la eliminación de sus
datos personales de la base de datos de PetBoutique. El proceso para la
eliminación de datos será implementado y gestionado de manera eficiente.
* Botón de Arrepentimiento: Los usuarios deberán tener la opción de cancelar o
revertir acciones significativas realizadas en la aplicación, como la eliminación de
una cuenta, durante un período de tiempo razonable.

**14. Cumplimiento Legal y Normativo**

* Regulaciones Aplicables: PetBoutique debe cumplir con todas las regulaciones y
normativas locales e internacionales relevantes para la protección de datos y
seguridad de la información.
* Revisiones Periódicas: La política de seguridad será revisada y actualizada
periódicamente para asegurar su adecuación y cumplimiento con los cambios en
las regulaciones y mejores prácticas.


***

# Diseño de Autenticación con Auth0 para aplicación Pet Boutique

Auth0 es una plataforma de autenticación y autorización basada en la nube que
proporciona características diseñadas para simplificar y fortalecer la seguridad de las
aplicaciones. A continuación, se describe la fundamentación de su elección y cómo se
llevará a cabo la implementación en el proyecto en desarrollo.

**1. Fundamentación de elección**

* Seguridad Avanzada: Proporciona características de seguridad avanzadas como la
autenticación multifactor (MFA), detección de anomalías y protección contra ataques
de fuerza bruta. Estas características son esenciales para proteger los datos sensibles y
garantizar que solo usuarios autorizados puedan acceder a la aplicación.

* Protección Contra Amenazas: Auth0 proporciona medidas avanzadas para
proteger contra ataques comunes como fuerza bruta y phishing, mediante la
detección de anomalías y bloqueos automáticos.

* Facilidad de Implementación: La integración es rápida y sencilla por sus SDKs y
documentación. Permite implementar la autenticación y autorización de manera
eficiente, reduciendo tiempo y recursos.

* Integración Simplificada: Auth0 facilita la integración con aplicaciones móviles y
sistemas backend a través de una variedad de herramientas y soporte técnico,
reduciendo el tiempo de implementación.

* Gestión Centralizada: Ofrece una plataforma centralizada para la gestión de
usuarios, simplificando la recuperación de contraseñas y el mantenimiento de
sesiones.

* Escalabilidad y Mantenimiento: Es altamente escalable, puede crecer junto con la
aplicación sin comprometer el rendimiento o la seguridad.

* Conformidad y Protección de Datos: Cumple con diversas normativas de
protección de datos, asegurando que la gestión de datos de los usuarios se realice de
manera segura y conforme a las leyes vigentes.

**2. Implementación**

_2.1. Configuración en Auth0_

* Registro de la Aplicación: registraremos nuestra aplicación en el panel de
Auth0, configurando parámetros como el dominio, el cliente ID y el cliente
secreto.

* Configuración de Autenticación: definiremos los flujos de autenticación
necesarios, como el inicio de sesión social y el registro de usuarios.

* Definición de Reglas: configuraremos reglas y permisos según las
necesidades de la aplicación, asignando roles específicos para acceder a ciertas
partes de la aplicación.

_2.2. Integración en la Aplicación Móvil_

* SDK de Auth0: Utilizaremos el SDK de Auth0 para Android para
implementar el flujo de autenticación en la aplicación.

* Login y Registro: Implementaremos pantallas y procesos de inicio
de sesión y registro que se comunicarán con Auth0.

* Token Management: Manejar los tokens JWT proporcionados por
Auth0 para autenticar las solicitudes en la aplicación.

_2.3. Configuración del Backend (Django y MySQL)_

* Validación de Tokens: Configuraremos nuestro backend en Django para
validar los tokens JWT proporcionados por Auth0 en cada solicitud, utilizando
bibliotecas como django-rest-framework-jwt.

* Protección de Endpoints: Aseguraremos que los endpoints de la API estén
protegidos y solo accesibles para usuarios autenticados y autorizados.