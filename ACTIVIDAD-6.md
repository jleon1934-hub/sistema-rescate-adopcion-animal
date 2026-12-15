
# ACTIVIDAD #6: IMPLEMENTACIÓN DE DISEÑO ADAPTABLE Y LAYOUT

## 1. Introducción

La presente actividad consiste en implementar un diseño web adaptable (Responsive Web Design) en el Sistema de Control de Rescate y Adopción Animal.

Se integró la biblioteca de componentes desarrollada en la Actividad #5 y se adaptaron las páginas principales para facilitar su visualización en computadoras, tabletas y teléfonos celulares.

## 2. Objetivo

Integrar el Design System y aplicar técnicas de diseño adaptable mediante CSS3, Flexbox, Grid y Media Queries, garantizando una presentación organizada y accesible en diferentes tamaños de pantalla.

## 3. Páginas adaptadas

Se realizaron modificaciones en las siguientes páginas:

- **index.html:** página principal o dashboard del sistema.
- **reportar.html:** formulario para registrar un nuevo caso de rescate.
- **rescates.html:** listado de casos registrados.

Las tres páginas utilizan la hoja de estilos compartida:

`design-system/css/styles.css`

## 4. Tecnologías utilizadas

- HTML5: estructura semántica de las páginas.
- CSS3: presentación visual y estilos.
- CSS Flexbox: distribución flexible de elementos.
- CSS Grid: organización de tarjetas y secciones.
- Media Queries: adaptación según el tamaño de pantalla.
- Git y GitHub: control de versiones y gestión de ramas.

## 5. Implementación del diseño adaptable

### 5.1. Adaptación de la navegación

Se implementó una distribución horizontal para pantallas grandes y vertical para dispositivos móviles.

### 5.2. Adaptación del dashboard

Se utilizaron CSS Grid y Flexbox para organizar las tarjetas informativas y las acciones principales.

### 5.3. Adaptación del formulario

Se ajustaron los campos, botones y grupos de opciones para aprovechar el espacio disponible en dispositivos móviles.

### 5.4. Adaptación del listado de rescates

La tabla conserva sus seis columnas en pantallas grandes. En dispositivos móviles, cada registro se presenta como una tarjeta con sus respectivos datos identificados.

### 5.5. Media Queries

Se establecieron reglas de adaptación para diferentes resoluciones, incluyendo:

- Pantallas de escritorio.
- Pantallas intermedias o tabletas.
- Dispositivos móviles con ancho inferior a 768 píxeles.

## 6. Justificación del diseño

Se utilizó una hoja de estilos compartida para mantener la consistencia visual entre las páginas.

Flexbox facilita la distribución de elementos en una dimensión, mientras que Grid permite organizar tarjetas y secciones en varias columnas.

Las Media Queries permiten modificar la presentación según el ancho de pantalla. En el listado de rescates, la transformación de filas en tarjetas facilita la lectura en dispositivos pequeños.

## 7. Pruebas de funcionamiento

Se deben realizar pruebas de visualización en los siguientes tamaños:

| Dispositivo | Resolución de referencia | Resultado |
|---|---|---|
| Computadora | 1366 px | Pendiente de verificar |
| Tablet | 768 px | Pendiente de verificar |
| Celular | 375 px | Pendiente de verificar |

También se debe comprobar:

- Navegación entre las tres páginas.
- Visualización correcta del formulario.
- Presentación del listado de rescates.
- Ausencia de desbordamiento horizontal.
- Consistencia de colores, botones y tarjetas.

## 8. Validación del código

Se utilizarán las siguientes herramientas:

- Validador HTML del W3C: https://validator.w3.org/
- Validador CSS del W3C: https://jigsaw.w3.org/css-validator/

Los resultados de validación se incorporarán como evidencias después de realizar las pruebas.

## 9. Evidencias

Se incorporarán capturas de pantalla de:

1. Dashboard en computadora.
2. Dashboard en celular.
3. Formulario de reporte en computadora.
4. Formulario de reporte en celular.
5. Listado de rescates en computadora.
6. Listado de rescates en celular.
7. Validación del código HTML y CSS.
8. Rama y commits de GitHub.

## 10. Conclusión

La implementación del diseño adaptable permitió integrar la biblioteca de componentes del proyecto con las páginas principales del sistema.

El uso de Flexbox, Grid y Media Queries proporciona una estructura flexible que facilita la visualización de la información en distintos dispositivos.

La actividad fortalece la organización del código CSS, la reutilización de componentes y las buenas prácticas de desarrollo web adaptable.
