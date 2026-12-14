# Hanmoo — Academia de Taekwondo

> Sitio web en PHP para una academia de taekwondo.

## Descripción

Sitio web de la academia de taekwondo **Hanmoo**, con secciones de quiénes somos, programas, horarios de clases, instructores, noticias, inscripción y contacto. Construido en PHP con includes para las partes comunes y Sass para los estilos.

## Stack

- PHP
- Sass / SCSS
- JavaScript + jQuery
- Bootstrap

## Páginas

| Archivo | Sección |
|---|---|
| `index.php` | Portada |
| `quienes.php` | Quiénes somos |
| `taekwondo.php` | El taekwondo |
| `entrenadores.php` | Instructores |
| `noticias.php` | Noticias |
| `inscripcion.php` | Inscripción |
| `contacto.php` | Contacto |
| `parts/` | Cabecera, pie y fragmentos compartidos |

## Requisitos

- PHP 7 o superior
- Un compilador de Sass para `sass/`

## Instalación y uso

```bash
php -S localhost:8000
# abrir http://localhost:8000
```

## Estructura del proyecto

```
css/
    animate.css
    bootstrap.css
    icomoon.css
    style.css
    superfish.css
fonts/
    bootstrap/
    icomoon/
images/
    1.jpg
    2.jpg
    blog-1.jpg
    fit-boxing.svg
    fit-cycling.svg
    fit-dumbell.svg
    fit-massage.svg
    fit-swimming.svg
    ...
js/
    bootstrap.min.js
    google_map.js
    hoverIntent.js
    jquery.easing.1.3.js
    jquery.min.js
    jquery.stellar.min.js
    jquery.waypoints.min.js
    main.js
    ...
parts/
    footer.php
    header.php
sass/
    bootstrap/
    _bootstrap-compass.scss
    _bootstrap-mincer.scss
    _bootstrap-sprockets.scss
    bootstrap.scss
    style.scss
contacto.php
...
```

## Notas

- La base visual proviene de una plantilla HTML5 de FreeHTML5.co, adaptada para la academia (créditos en `README.txt`).
