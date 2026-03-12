# Modern Art Gallery

Website de dos páginas para una galería de arte moderno. Proyecto desarrollado como tarea entregable de CSS.

## Demo

- **Homepage** — Sección hero, información de la galería, grid de imágenes y footer
- **Location** — Mapa interactivo con la ubicación de la galería y datos de contacto

## Tecnologías

- HTML5 semántico
- SCSS (Sass) con arquitectura de parciales
- CSS Grid y Flexbox
- Diseño responsive (mobile-first)
- Google Fonts (Big Shoulders Display + Outfit)

## Estructura

```
├── index.html          # Homepage
├── location.html       # Página de ubicación
├── scss/               # Código fuente SCSS
│   ├── main.scss       # Entry point
│   ├── _variables.scss # Colores, tipografía, spacing
│   ├── _mixins.scss    # Breakpoints, helpers tipográficos
│   ├── _base.scss      # Reset y estilos base
│   ├── _components.scss# Botones, iconos sociales
│   └── _layout.scss    # Layouts de cada sección
├── css/                # CSS compilado
├── assets/
│   ├── images/         # Imágenes hero y mapa
│   └── icons/          # Iconos SVG
```

## Responsive

| Breakpoint | Min-width | Layout |
|------------|-----------|--------|
| Mobile     | 0px       | Una columna |
| Tablet     | 768px     | Dos columnas |
| Desktop    | 1024px    | Tres columnas |

## Compilación SCSS

```bash
# Con Dart Sass
sass scss/main.scss css/main.css --watch

# O usar la extensión "Live Sass Compiler" en VS Code
```
