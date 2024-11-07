# 1. Introducción  
Este proyecto tiene como objetivo desarrollar una aplicación móvil para **Pet Boutique**, facilitando la compra de productos para mascotas. La aplicación incluye funcionalidades como registro de usuarios, carrito de compras y un menú de navegación accesible. Las pruebas exhaustivas aseguran su correcto funcionamiento y experiencia de usuario.

---

# 2. Planificación del Proyecto  

## 2.1. Metodología  
- Se adopta una **metodología ágil** dividida en sprints.  
- Cada sprint incluye el desarrollo de funcionalidades y ejecución de pruebas.  

## 2.2. Sprints Realizados  
- **Sprint 0**: Análisis, diseño y recopilación de requerimientos.  
- **Sprint 1**: Desarrollo del prototipo con navegación básica.  
- **Sprint 2**: Desarrollo del proyecto con las implementación de pruebas automatizadas utilizando Appium y JUnit.

---

# 3. Pruebas  

## 3.1. Tipos de Pruebas Ejecutadas  

### 3.1.1. Pruebas Funcionales  
Se validaron las funcionalidades principales de la aplicación:  
- Menú de navegación  
- Login  
- Registro  
- Carrito de compras  
- Contacto  

### 3.1.2. Pruebas No Funcionales  
Se evaluaron aspectos adicionales de la aplicación, como:  
- **Usabilidad**: Asegurar que la app sea fácil de usar.  
- **Compatibilidad**: Verificación en múltiples dispositivos.  
- **Performance**: Evaluación del tiempo de carga.  
- **Seguridad**: Validación de autenticación y cifrado.  

### 3.1.3. Pruebas Automatizadas (Sprint 2)  
A partir del **Sprint 2**, se utilizaron Appium y JUnit para automatizar los casos de prueba en dispositivos Android.  

- **Appium**: Automatización de la interacción con la app en dispositivos móviles.  
- **JUnit**: Organización y ejecución estructurada de los casos de prueba.  

---

# 4. Casos de Prueba  

## 4.1. Plantilla de Casos de Prueba  
- ID  
- Título  
- Descripción  
- Precondiciones  
- Pasos  
- Resultado Esperado  
- Pass/Fail  
- Prioridad  

## 4.2. Ejemplos de Casos de Prueba Funcionales  

### TC001 - Menú de Navegación Visible  
- **Descripción**: Verificar que el menú de navegación sea visible al abrir la app.  
- **Precondiciones**: La aplicación debe estar instalada.  
- **Resultado Esperado**: El menú debe ser accesible.  
- **Etiquetas**: Funcional, Usabilidad  

### TC002 - Menú Adaptable a Diferentes Dispositivos  
- **Descripción**: Verificar la adaptación del menú en dispositivos con diferentes resoluciones.  
- **Resultado Esperado**: El menú se adapta a cualquier dispositivo.  
- **Etiquetas**: Compatibilidad, No Funcional  

---

## 4.3. Ejemplos de Casos de Prueba Automatizados  

### TC003 - Registro de Usuario Automatizado  
- **Descripción**: Validar que el flujo de registro funcione correctamente.  
- **Resultado Esperado**: El usuario se registra sin errores.  
- **Herramientas Utilizadas**: Appium y JUnit  

### TC004 - Formulario de Contacto Automatizado  
- **Descripción**: Verificar que el formulario de contacto se complete y envíe correctamente.  
- **Resultado Esperado**: Se muestra un mensaje de confirmación.  

---

# 5. Etiquetas Utilizadas en los Casos de Prueba  
- **Funcional**: Verificación de funcionalidades clave.  
- **Automatizado**: Pruebas ejecutadas con Appium y JUnit.  
- **Usabilidad**: Asegurar que la app sea fácil de usar.  
- **Compatibilidad**: Verificación en varios dispositivos.  
- **Performance**: Medición del tiempo de respuesta.  
- **Seguridad**: Evaluación de autenticación y protección de datos.  

---

# 6. Herramientas Utilizadas  

## 6.1. Appium  
Appium es una herramienta de automatización utilizada para pruebas en dispositivos Android e iOS. Permite emular la interacción de los usuarios y validar funcionalidades clave en diferentes dispositivos móviles.  

## 6.2. JUnit  
JUnit es un framework de pruebas para Java que organiza y ejecuta casos de prueba de manera estructurada. Se utilizó para gestionar las pruebas automatizadas en este proyecto.  

---

# 7. Evolución de las Pruebas por Sprint  
- **Sprint 1**: Pruebas manuales para validar las funcionalidades básicas.  
- **Sprint 2**: Implementación de pruebas automatizadas con Appium y JUnit.  

---

# 8. Enlace a los Casos de Prueba  
Puedes consultar los casos de prueba completos aquí:  
# [Ver la plantilla completa de Test Cases](https://docs.google.com/spreadsheets/d/168XNVdiUR-PFUxo5NAjGr4-yzQADiHeM/edit?gid=2024596366#gid=2024596366).
# [Ver los Tests automatizados usando Appium y la estructura de JUnit ](https://drive.google.com/file/d/1SuGuCMGMQGhyrXyUZ1ksnKBVQ4BKlqJK/view?usp=sharing)

