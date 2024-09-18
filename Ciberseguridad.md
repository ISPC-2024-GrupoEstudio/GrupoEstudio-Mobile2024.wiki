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

2.1. Autenticación y Control de Acceso
Política: Implementar autenticación multifactor (MFA) para el acceso a la aplicación y al
backend. Las contraseñas deben cumplir con requisitos mínimos de complejidad, y se
deben emplear tokens seguros para la autenticación de usuarios.
Vulnerabilidades/Prevención: Ataques de fuerza bruta y robo de credenciales. La
autenticación multifactor añade una capa adicional de protección. Se utilizarán medidas
como bloqueos temporales tras varios intentos fallidos e implementación de CAPTCHA.

2.2. Encriptación de Datos
Política: Toda la comunicación entre el cliente y el servidor debe estar protegida mediante
HTTPS (SSL/TLS). Además, los datos sensibles deben encriptarse tanto en tránsito como en
reposo, utilizando algoritmos robustos como AES-256 para los datos almacenados y TLS
para la transmisión.
Vulnerabilidades/Prevención: Intercepción de datos y acceso no autorizado. La
encriptación protege los datos de ser interceptados o accedidos sin autorización.

2.3. Seguridad en la API
Política: Aplicar autenticación y autorización en las APIs mediante el uso de tokens JWT o
Auth0, validando todas las entradas del usuario antes de procesarlas.
Vulnerabilidades/Prevención: Acceso no autorizado e inyecciones SQL. La validación de las
entradas y el uso de tokens seguros previenen ataques de inyección y accesos
malintencionados a la API.

2.4. Gestión de Sesiones
Política: Implementar políticas de caducidad de sesión y manejar los tokens de sesión de
forma segura, asegurando su expiración y revocación en caso de actividad sospechosa.
Vulnerabilidades/Prevención: Secuestro de sesión. Los tokens expiran automáticamente
tras un periodo de inactividad o uso indebido, minimizando el riesgo de sesiones
comprometidas.

2.5. Protección contra Malware y Código Malicioso
Política: Realizar análisis de seguridad continuos en el código fuente y en las dependencias
de terceros para detectar y prevenir la inclusión de código malicioso.
Vulnerabilidades/Prevención: Inyecciones y ejecución remota de código. Los análisis de
código permiten detectar vulnerabilidades antes de que se conviertan en problemas
críticos.

2.6. Control de Acceso Físico
Política: Asegurar los dispositivos de desarrollo y producción mediante controles físicos,
como el uso de contraseñas seguras, bloqueo automático y acceso restringido a áreas
críticas.
Vulnerabilidades/Prevención: Acceso físico no autorizado. Los controles físicos protegen
contra accesos no autorizados a dispositivos que contienen datos sensibles.

2.7. Pruebas de Seguridad y Respuesta a Incidentes
Política: Implementar pruebas de seguridad regulares (penetración, análisis de
vulnerabilidades) y disponer de un plan de respuesta a incidentes que incluya protocolos
de detección, respuesta y mitigación de ataques.
Vulnerabilidades/Prevención: Fugas de datos y ataques. Las pruebas regulares permiten
identificar debilidades y el plan de respuesta garantiza una actuación rápida ante
incidentes.

**3. Integración de Ciberseguridad con Testing**

3.1. Testing de Seguridad
Política: Incorporar pruebas de seguridad en todas las etapas del ciclo de desarrollo, desde
el diseño hasta el despliegue. Se deben realizar pruebas de penetración y análisis de
vulnerabilidades regularmente.
Vulnerabilidades/Prevención: Vulnerabilidades no detectadas. Las pruebas de seguridad
garantizan que las posibles brechas se identifiquen antes de que la aplicación sea puesta
en producción.

3.2. Testing de Autenticación y Control de Acceso
Política: Verificar la robustez de los mecanismos de autenticación y control de acceso,
mediante simulaciones de ataques como fuerza bruta y suplantación de identidad.
Vulnerabilidades/Prevención: Fallos en autenticación. Las pruebas aseguran que los
mecanismos de autenticación sean lo suficientemente robustos para prevenir ataques.

3.3. Testing de APIs
Política: Realizar pruebas específicas de seguridad para las APIs, verificando la correcta
implementación de los controles de acceso y la validación de las entradas.
Vulnerabilidades/Prevención: Exposición de datos. Las pruebas garantizan que las APIs no
expongan información sensible ni sean vulnerables a ataques comunes como inyecciones
SQL.

3.4. Testing de Encriptación
Política: Validar que los datos sensibles están encriptados tanto en tránsito como en
reposo, mediante pruebas que simulen ataques de interceptación.
Vulnerabilidades/Prevención: Datos expuestos. Las pruebas verifican que la encriptación
está adecuadamente implementada, asegurando la protección de la información sensible.

**4. Basado en la Norma Internacional ISO/IEC 27001:2023**

4.1. Operación de los Sistemas (Apartado 8)
Política: Establecer controles operacionales que aseguren que los sistemas se gestionen y
operen de acuerdo con las políticas de seguridad definidas.

Vulnerabilidades/Prevención: Cambios no autorizados o inseguros. Los controles
operacionales garantizan que cualquier cambio se realice conforme a las políticas
establecidas.

4.2. Evaluación del Desempeño (Apartado 9)
Política: Realizar auditorías regulares para evaluar la efectividad de los controles de
seguridad implementados, asegurando su eficacia continua.
Vulnerabilidades/Prevención: Controles ineficaces. Las evaluaciones periódicas aseguran
que las medidas de seguridad se mantengan actualizadas y efectivas frente a nuevas
amenazas.

**5. Autenticación: Comparativa entre Auth0 y JWT**

5.1. Implementación de Auth0
Política: Auth0 es una solución de autenticación y autorización en la nube que ofrece
características avanzadas como MFA y detección de anomalías. Su implementación es
rápida y robusta para aplicaciones móviles que requieren alta escalabilidad.
Vulnerabilidades/Prevención: Autenticación y autorización segura y escalable.

5.2. Implementación de JWT
Política: JWT permite una gestión más personalizada del proceso de autenticación,
ofreciendo control total sobre la implementación, pero con mayores necesidades de
mantenimiento. Es ideal para gestionar sesiones seguras en aplicaciones que requieren
autenticación descentralizada.
Vulnerabilidades/Prevención: Control sobre el manejo de tokens y sesiones.

5.3. Elección Recomendada: Auth0
Razones: Seguridad avanzada, facilidad de implementación y características adicionales
como autenticación multifactor y manejo de roles.
Vulnerabilidades/Prevención: Mejora de la seguridad general y simplificación del manejo
de autenticación.

5.4. Recomendaciones para Implementación
Autenticación con Auth0: Utilizar Auth0 para la autenticación en la aplicación móvil y
configurar el backend para validar tokens JWT proporcionados por Auth0. Implementar
MFA y otras características avanzadas para garantizar la protección de los datos de
usuario.

**6. Monitoreo y Auditoría**

6.1. Registro de Actividades y Auditoría
Política: Registrar todas las actividades críticas de los usuarios y eventos de seguridad,
incluyendo accesos, cambios de configuración y transacciones importantes. Utilizar
herramientas de análisis de seguridad para identificar comportamientos inusuales o
potencialmente maliciosos.
Vulnerabilidades/Prevención: Detección tardía de incidentes. Los registros detallados y el
análisis continuo permiten detectar y responder rápidamente a actividades sospechosas.

6.2. Revisión y Reporte
Política: Realizar revisiones periódicas de los registros de seguridad y generar informes de
auditoría para evaluar la efectividad de los controles y políticas de seguridad
implementados.
Vulnerabilidades/Prevención: Detección de brechas en la seguridad. Las revisiones y
auditorías periódicas aseguran que cualquier debilidad en la seguridad sea identificada y
corregida a tiempo.

**7. Protección Contra Vulnerabilidades Conocidas**

7.1. Actualización y Parches de Seguridad
Política: Mantener todas las librerías y dependencias actualizadas a sus versiones más
recientes, aplicando parches de seguridad y actualizaciones recomendadas.
Vulnerabilidades/Prevención: Vulnerabilidades conocidas en librerías y frameworks. La
actualización regular y el monitoreo de vulnerabilidades aseguran que las dependencias
no sean un punto débil en la seguridad de la aplicación.

7.2. Gestión de Configuración Segura
Política: Asegurar que la aplicación y los servidores estén configurados de manera segura
desde el inicio, evitando configuraciones predeterminadas inseguras. Revisar y ajustar
configuraciones de seguridad periódicamente.
Vulnerabilidades/Prevención: Configuraciones inseguras. Las configuraciones seguras por
defecto y revisiones periódicas evitan debilidades en la configuración que puedan ser
explotadas.

7.3. Seguridad en el Ciclo de Vida del Desarrollo
Política: Incorporar prácticas de seguridad desde el inicio del ciclo de desarrollo, como el
análisis estático de código y revisiones de seguridad en el diseño. Realizar pruebas de
seguridad y escaneos en el entorno de despliegue.
Vulnerabilidades/Prevención: Errores en el desarrollo y despliegue. Integrar seguridad en
el ciclo de vida del desarrollo reduce la probabilidad de introducir vulnerabilidades en la
aplicación.

7.4. Gestión de Accesos y Permisos
Política: Aplicar el principio de menor privilegio para asegurar que los usuarios y servicios
tengan solo los permisos necesarios para realizar sus funciones. Revisar y ajustar permisos
periódicamente.
Vulnerabilidades/Prevención: Acceso excesivo y privilegios innecesarios. Aplicar el
principio de menor privilegio minimiza el riesgo de accesos no autorizados y mal uso de
permisos.

**8. Respaldo y Recuperación**

8.1. Plan de Recuperación ante Desastres
Política: Establecer y documentar procedimientos para la recuperación de la aplicación en
caso de desastres, como pérdida de datos o fallos críticos. Realizar pruebas regulares del
plan de recuperación.
Vulnerabilidades/Prevención: Interrupciones graves y pérdida de datos. Un plan de
recuperación sólido asegura la continuidad del servicio y la recuperación rápida en
situaciones de desastre.

**9. Integración de Seguridad en el Proceso de Desarrollo Ágil**

9.1. Seguridad en Metodologías Ágiles
Política: Incorporar revisiones de seguridad y pruebas en cada iteración del desarrollo ágil,
asegurando que las vulnerabilidades sean identificadas y corregidas durante el desarrollo.
Vulnerabilidades/Prevención: Incorporación tardía de seguridad. Integrar seguridad en el
proceso ágil asegura que los problemas se detecten y aborden de manera continua, en
lugar de al final del ciclo de desarrollo.


***

