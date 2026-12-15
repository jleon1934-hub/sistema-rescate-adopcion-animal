
# Design System - Sistema de Rescate y Adopción Animal

## 1. Descripción

El presente Design System es una biblioteca de componentes visuales reutilizables desarrollada para el Sistema de Control de Rescate y Adopción Animal.

Su finalidad es establecer una identidad visual uniforme y facilitar el desarrollo de las interfaces del sistema.

## 2. Tecnologías utilizadas

- HTML5
- CSS3 puro
- Variables CSS
- Selectores avanzados
- Modelo de cajas (Box Model)
- Diseño responsive

## 3. Estructura del proyecto

```text
design-system/
│
├── index.html
├── README.md
│
└── css/
    └── styles.css
```

## 4. Paleta de colores

| Variable | Color | Uso |
|---|---|---|
| --color-primary | #287a62 | Color principal |
| --color-secondary | #64748b | Botones secundarios |
| --color-success | #198754 | Estados exitosos |
| --color-danger | #dc3545 | Alertas de peligro |
| --color-warning | #f0ad4e | Advertencias |
| --color-background | #f4f7f6 | Fondo general |

## 5. Componentes desarrollados

### 5.1 Botones

Se desarrollaron tres tipos:

- btn-primary: botón principal.
- btn-secondary: botón secundario.
- btn-danger: botón de peligro.

Incluyen efectos hover y focus-visible.

### 5.2 Formularios

Se implementaron los siguientes elementos:

- Campos de texto (input).
- Listas desplegables (select).
- Área de texto (textarea).
- Etiquetas descriptivas (label).

Incluyen bordes, padding y efectos de enfoque.

### 5.3 Tarjetas (Cards)

Las tarjetas permiten mostrar información de los animales registrados.

Incluyen:

- Nombre del animal.
- Especie.
- Edad.
- Responsable.
- Estado del rescate.

Utilizan box-shadow y bordes redondeados.

### 5.4 Alertas y Badges

Se implementaron indicadores visuales para representar:

- Urgencia alta.
- Urgencia media.
- Urgencia baja.
- Estados de los animales.
- Mensajes de éxito y advertencia.

## 6. Características CSS

- Variables personalizadas mediante :root.
- Modelo de cajas con box-sizing: border-box.
- Tipografía base Segoe UI.
- Selectores avanzados.
- Pseudoclases :hover, :focus-visible y :required.
- Sombras mediante box-shadow.
- Bordes redondeados mediante border-radius.
- Diseño adaptable mediante media queries.

## 7. Visualización

Para visualizar la biblioteca, abrir el archivo index.html en un navegador web.

## 8. Conclusión

El desarrollo del Design System permite establecer una línea gráfica uniforme para el Sistema de Control de Rescate y Adopción Animal.

La biblioteca facilita la reutilización de componentes, mejora la organización del código y permite mantener una interfaz consistente.
