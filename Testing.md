# 1. Introducción
Este proyecto tiene como objetivo desarrollar una aplicación móvil para **Pet Boutique**, que facilite la compra de productos para mascotas. Se implementarán diversas funcionalidades como registro, carrito de compras, menú de navegación, entre otras, y se realizarán pruebas exhaustivas para garantizar su correcto funcionamiento y accesibilidad.

# 2. Planificación del Proyecto

## Metodología:
- Se seguirá una metodología ágil, dividiendo el trabajo en sprints.
- Cada sprint incluye tanto el desarrollo de funcionalidades como la planificación y ejecución de pruebas.

## Sprints Realizados:
- **Sprint 0**: Análisis, diseño, requerimientos.
- **Sprint 1**: Desarrollo del prototipo y navegación básica, sin funcionalidad avanzada.

# 3. Pruebas

## Tipos de Pruebas Ejecutadas

### Funcionales:
Se verificaron las funcionalidades clave de la aplicación para garantizar que funcionan según lo esperado. Estas incluyen:

- Menú de navegación
- Login
- Registro
- Carrito de compras
- Contacto

### No Funcionales:
Se realizaron pruebas que no involucran la funcionalidad directa de la aplicación, sino aspectos como el rendimiento y la accesibilidad:

- **Usabilidad**: Asegurar que la app sea fácil de usar.
- **Compatibilidad**: Verificación en múltiples dispositivos y resoluciones.
- **Performance**: Tiempo de carga de las diferentes pantallas.
- **Seguridad**: Protecciones como autenticación y cifrado de datos.

### Pruebas Exploratorias:
Se recorrieron diferentes partes de la aplicación sin un conjunto predefinido de pruebas, buscando identificar posibles errores.

### Smoke Testing:
Pruebas rápidas para validar que las funcionalidades esenciales de la aplicación estén operativas.

### Pruebas de Regresión:
Validación de que las nuevas modificaciones no afecten las funcionalidades existentes.

# 4. Casos de Prueba

## 4.1. Plantilla de Casos de Prueba
Se utilizó la siguiente plantilla para todos los casos de prueba:

- ID
- Título
- Descripción
- Precondiciones
- Datos de Prueba
- Pasos
- Resultado Esperado
- Pass/Fail
- Prioridad
- Etiquetas
- Evidencia
- Diseñado por
- Ejecutado por
- Fecha de Ejecución
- Comentarios

## 4.2. Ejemplos de Casos de Prueba Funcionales

### TC001 - Menú de Navegación Visible
- **Descripción**: Verificar que el menú de navegación es visible al abrir la app.
- **Precondiciones**: La aplicación debe estar instalada.
- **Datos de Prueba**: N/A
- **Pasos**: 
    1. Abrir la app y deslizar para mostrar el menú.
- **Resultado Esperado**: El menú debe ser visible y accesible.
- **Etiquetas**: `#Funcional`, `#Usabilidad`

### TC002 - Responsive del Menú en Diferentes Dispositivos
- **Descripción**: Verificar que el menú de navegación se adapta correctamente a diferentes tamaños de pantallas.
- **Precondiciones**: Probar en distintos dispositivos.
- **Datos de Prueba**: N/A
- **Pasos**: 
    1. Abrir la app en diferentes dispositivos y verificar el menú.
- **Resultado Esperado**: El menú debe adaptarse en cada dispositivo.
- **Etiquetas**: `#NoFuncional`, `#Compatibilidad`
## TC029 - Test Automatizado de API (CRUD) usando Postman y Newman

**Descripción**: Este caso de prueba automatiza la verificación de las operaciones CRUD (Create, Read, Update, Delete) de las APIs del sistema utilizando Postman y Newman.

**Objetivo**: Asegurar que las rutas principales de la API funcionan correctamente bajo diversas solicitudes y que los reportes se generan automáticamente después de ejecutar las pruebas.

**Herramientas**: 
- **Postman** para configurar y ejecutar las solicitudes CRUD.
- **Newman** para automatizar la ejecución de las pruebas y generar reportes.

**Resultado esperado**: Todas las operaciones CRUD deben ejecutarse correctamente y los reportes deben reflejar el éxito de las solicitudes sin errores.

**Resultado actual**: Todas las solicitudes (GET, POST, PUT, DELETE) se ejecutaron con éxito y los reportes fueron generados correctamente.

**Evidencia**: Los archivos de colección y reporte han sido subidos a GitHub en la carpeta correspondiente.


## 4.3. Ejemplos de Casos de Prueba No Funcionales

### TC010 - Tiempos de Carga del Menú
- **Descripción**: Verificar que el menú se carga en menos de 2 segundos.
- **Precondiciones**: Probar en varios dispositivos.
- **Datos de Prueba**: Tiempo de carga.
- **Pasos**: 
    1. Medir el tiempo desde que se abre la app hasta que el menú es visible.
- **Resultado Esperado**: El menú debe cargar en menos de 2 segundos.
- **Etiquetas**: `#Performance`, `#Usabilidad`

### TC011 - Accesibilidad del Menú
- **Descripción**: Verificar que el menú es accesible para personas con discapacidades.
- **Precondiciones**: La app debe ser compatible con lectores de pantalla.
- **Datos de Prueba**: Uso de tecnologías de asistencia.
- **Pasos**: 
    1. Abrir la app usando un lector de pantalla y verificar que el menú puede ser navegado.
- **Resultado Esperado**: El menú debe ser navegable mediante lector de pantalla.
- **Etiquetas**: `#Accesibilidad`


# 5. Etiquetas Utilizadas en los Casos de Prueba

- **#Funcional**: Verifica las funcionalidades clave de la app.
- **#Usabilidad**: Asegura que la app sea fácil de usar.
- **#Regresión**: Verifica que los cambios no afecten funcionalidades previas.
- **#Seguridad**: Evalúa la protección de datos y autenticación.
- **#Compatibilidad**: Verifica la app en varios dispositivos.
- **#Performance**: Evalúa el rendimiento.
- **#Accesibilidad**: Verifica la accesibilidad para personas con discapacidades.


##  [Ver la plantilla completa del Test Cases](https://docs.google.com/spreadsheets/d/168XNVdiUR-PFUxo5NAjGr4-yzQADiHeM/edit?usp=sharing&ouid=114726925319630721546&rtpof=true&sd=true)
