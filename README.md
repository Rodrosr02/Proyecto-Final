° Proyecto Final Introducción

*Autor: Santiago Rodriguez Rojas  
*Correo: Sanrodriguez@cesde.net  
*Teléfono: +57 313 636 6379

° Descripción general
Este proyecto es un sitio web de múltiples páginas con temática del **Ecosistema Apple**. Fue construido con HTML5 y CSS puros, aplicando los conceptos del Submódulo 1: modelo de caja, posicionamiento, Flexbox, pseudo-elementos y animaciones.

El sitio cuenta con cuatro páginas:


° `index.html` Landing page principal con hero, cards de productos, video y audio 
° `tabla.html` Ejercicios de tablas HTML con `rowspan`, `colspan` y estilos 
° `listas.html` Listas ordenadas, desordenadas, combinadas y de definición 
° `formularios.html` Formulario de registro con todos los tipos de inputs 


° Estructura de archivos
```
proyecto/
├── index.html
├── tabla.html
├── listas.html
├── formularios.html
├── style.css
├── images/
│   └── Ecosistema.jpg
└── audio/
    └── audio1.flac
```


° Hoja de estilos externa (`style.css`)
Todas las páginas comparten un único archivo CSS externo. Esto se hace mediante la etiqueta `<link>` en el `<head>` de cada HTML:

```html
<link rel="stylesheet" href="style.css">
```

° Requerimientos aplicados

° 1. Modelo de caja y posicionamiento
Se utilizaron las propiedades `margin`, `padding` y `border` para controlar el espacio interno y externo de los elementos. Las variables CSS (`--radius`, `--max-width`, etc.) permiten mantener consistencia en todos los componentes.


° 2. Selectores, colores y tipografías
° Selectores de clase (`.card`, `.form-card`, `.nav-inner`) para estilizar componentes reutilizables.
° Pseudo-clases (`:hover`, `:focus`, `:nth-child(even)`, `:last-child`) para estados interactivos.
° Pseudo-elementos (`::before`, `::after`) para decoraciones sin agregar HTML extra.
° Paleta de colores definida con custom properties en `:root`.
° Tipografías de Google Fonts: `DM Serif Display` para títulos, `DM Sans` para cuerpo de texto.


° 3. Maquetación con Flexbox
Flexbox se usó en múltiples secciones para organizar elementos en filas o columnas de forma responsiva:

° Navegación (`nav`): `display: flex` para alinear los links horizontalmente.
° Cards de productos (`.cards-grid`): Grid de tres columnas con `grid-template-columns: repeat(3, 1fr)`.
° Formulario (`.form-actions`): `display: flex; gap: 0.75rem` para alinear los botones lado a lado.
° Footer (`.footer-inner`): `display: flex; justify-content: space-between` para distribuir la información.


° 4. Interactividad Visual con CSS puro
Sin usar JavaScript, se implementaron las siguientes interacciones:

a) Hover en cards de productos — barra superior animada (`::before`)
b) Hover en navegación — subrayado animado (`::after`)
c) Zoom en imagen hero
d) Cambio de color en lista de ejemplos
e) Focus en inputs del formulario


° Integración con otros módulos (Nivel 1)
Este proyecto está diseñado como el **frontend estático** (Nivel 1) que se conectará con los módulos posteriores:


° Módulo de Registro (`formularios.html`)
El formulario captura: nombre, correo y teléfono del usuario. En la integración con **Backend (Java/Spring Boot)**, estos datos serán enviados mediante una petición HTTP al servidor, el cual los validará y los almacenará en la base de datos diseñada por el equipo.


° Módulo de Consulta (`tabla.html`)
Las tablas HTML que actualmente muestran datos estáticos se poblarán dinámicamente con registros obtenidos desde la base de datos a través de endpoints REST.


° Flujo general de integración
Usuario (HTML/CSS)
       ↓
   Formulario
       ↓
   Backend Java/Spring Boot  ←→  Base de Datos (Equipo 1)
       ↓
   Respuesta / Redirección


° Notas técnicas
- El sitio es **responsivo**: se adapta a pantallas de móvil, tablet y escritorio mediante `@media queries`.
- No se utilizó ningún framework CSS (Bootstrap, Tailwind, etc.). Todo el CSS fue escrito manualmente.
- El archivo `style.css` está comentado por secciones para facilitar la lectura y el mantenimiento.
