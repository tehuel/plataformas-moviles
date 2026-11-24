---
title: "3.2: Diseño responsivo y grilla de Bootstrap"
weight: 20
tipo: "apunte"
opcional: false
---

Una misma página web se abre en celulares, tablets y monitores grandes. En lugar de diseñar un sitio distinto para cada dispositivo, adaptamos la disposición del contenido según el ancho disponible.

## Diseño responsivo y media queries

El **diseño responsivo** (*responsive design*) busca que un mismo sitio web se adapte y se vea bien en distintos tamaños de pantalla: celulares, tablets y computadoras de escritorio.

![Animación de un diseño web adaptándose a distintos tamaños de pantalla](/img/responsive-clipart.gif)

Para lograrlo partimos de tres elementos fundamentales:

1. **Etiqueta `viewport` en el `<head>`**: le indica al navegador móvil que ajuste el ancho de la página al ancho real de la pantalla del dispositivo:
   ```html
   <meta name="viewport" content="width=device-width, initial-scale=1.0">
   ```
2. **Breakpoints y enfoque *mobile-first***: diseñamos primero para pantallas chicas (móvil) y definimos **puntos de corte** (*breakpoints*, medidas de ancho en píxeles) a partir de los cuales el diseño se reorganiza para aprovechar pantallas más grandes.
3. **[Media Queries (`@media`)](https://developer.mozilla.org/es/docs/Web/CSS/CSS_media_queries/Using_media_queries)**: reglas de CSS que aplican estilos solo cuando se cumple una condición (como superar cierto ancho mínimo con `min-width`):

```css
/* Estilo base (móvil) */
body {
    background-color: cadetblue;
}

/* A partir de 768px de ancho (tablet / escritorio) */
@media (min-width: 768px) {
    body {
        background-color: lightsteelblue;
    }
}
```

## Bootstrap

Escribir y mantener todas las media queries a mano para cada pantalla lleva mucho trabajo. [Bootstrap](https://getbootstrap.com/) es un framework CSS *mobile-first* que ya trae resuelto un [sistema de grilla](#sistema-de-grilla-y-breakpoints) con breakpoints predefinidos y [componentes reutilizables](/temas/3-css/3-bootstrap-componentes/) listos para usar.

### Instalación

Para usar Bootstrap por CDN alcanza con incluir su hoja de estilos CSS en el `<head>` y su archivo JavaScript antes de cerrar el `<body>` (ver [Quick start en la documentación oficial](https://getbootstrap.com/docs/5.3/getting-started/introduction/#quick-start)):

```html
<!doctype html>
<html lang="es">
  <head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Bootstrap demo</title>
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.9/dist/css/bootstrap.min.css" rel="stylesheet">
  </head>
  <body>
    <h1>Hola, mundo!</h1>
    <script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.9/dist/js/bootstrap.bundle.min.js"></script>
  </body>
</html>
```

## Sistema de grilla y breakpoints

La [grilla de Bootstrap](https://getbootstrap.com/docs/5.3/layout/grid/) organiza la página dividiendo el ancho disponible en **12 columnas** mediante tres niveles de estructura:

1. **[Contenedor (`container`)](https://getbootstrap.com/docs/5.3/layout/containers/)**: centra la página y define sus márgenes laterales.
2. **Fila (`row`)**: agrupa horizontalmente un conjunto de columnas (con separación ajustable mediante [gutters `g-*`](https://getbootstrap.com/docs/5.3/layout/gutters/)).
3. **Columnas (`col-*`)**: indican cuántas de las 12 partes ocupa cada bloque. El **contenido** (textos, tarjetas, imágenes) va siempre dentro de las columnas y se adapta a su ancho.

<div class="row gy-2 text-center font-monospace small my-3">
  <div class="col-1 py-2 bg-secondary-subtle">col-1</div>
  <div class="col-1 py-2 bg-secondary bg-opacity-50">col-1</div>
  <div class="col-1 py-2 bg-secondary-subtle">col-1</div>
  <div class="col-1 py-2 bg-secondary bg-opacity-50">col-1</div>
  <div class="col-1 py-2 bg-secondary-subtle">col-1</div>
  <div class="col-1 py-2 bg-secondary bg-opacity-50">col-1</div>
  <div class="col-1 py-2 bg-secondary-subtle">col-1</div>
  <div class="col-1 py-2 bg-secondary bg-opacity-50">col-1</div>
  <div class="col-1 py-2 bg-secondary-subtle">col-1</div>
  <div class="col-1 py-2 bg-secondary bg-opacity-50">col-1</div>
  <div class="col-1 py-2 bg-secondary-subtle">col-1</div>
  <div class="col-1 py-2 bg-secondary bg-opacity-50">col-1</div>

  <div class="col-2 py-2 bg-secondary bg-opacity-50">col-2</div>
  <div class="col-2 py-2 bg-secondary-subtle">col-2</div>
  <div class="col-2 py-2 bg-secondary bg-opacity-50">col-2</div>
  <div class="col-2 py-2 bg-secondary-subtle">col-2</div>
  <div class="col-2 py-2 bg-secondary bg-opacity-50">col-2</div>
  <div class="col-2 py-2 bg-secondary-subtle">col-2</div>

  <div class="col-3 py-2 bg-secondary-subtle">col-3</div>
  <div class="col-3 py-2 bg-secondary bg-opacity-50">col-3</div>
  <div class="col-3 py-2 bg-secondary-subtle">col-3</div>
  <div class="col-3 py-2 bg-secondary bg-opacity-50">col-3</div>

  <div class="col-4 py-2 bg-secondary bg-opacity-50">col-4</div>
  <div class="col-4 py-2 bg-secondary-subtle">col-4</div>
  <div class="col-4 py-2 bg-secondary bg-opacity-50">col-4</div>

  <div class="col-6 py-2 bg-secondary-subtle">col-6</div>
  <div class="col-6 py-2 bg-secondary bg-opacity-50">col-6</div>

  <div class="col-4 py-2 bg-secondary bg-opacity-50">col-4</div>
  <div class="col-8 py-2 bg-secondary-subtle">col-8</div>

  <div class="col-12 py-2 bg-secondary-subtle">col-12</div>
</div>

Por ejemplo, `col-12` ocupa todo el ancho de la fila (12/12), `col-6` ocupa la mitad (6/12) y `col-4` ocupa un tercio (4/12).

> **Nota:** Existe la clase `col` automática sin número, pero en este curso preferimos ser siempre explícitos con el tamaño para tener control claro del diseño en cada pantalla.

### Breakpoints de Bootstrap

Al agregar un infijo de tamaño (`col-sm-nn`, `col-md-nn`, `col-lg-nn`) indicamos cuántas columnas ocupa un bloque **a partir de ese [breakpoint](https://getbootstrap.com/docs/5.3/layout/breakpoints/)**:

| Breakpoint | Infijo | Dimensión |
|---|---|---|
| Extra small | *(ninguno)* | <576px |
| Small | `sm` | ≥576px |
| Medium | `md` | ≥768px |
| Large | `lg` | ≥992px |
| Extra large | `xl` | ≥1200px |
| Extra extra large | `xxl` | ≥1400px |
{.table}

```goat
XS ---------------------------------------------------->
        SM -------------------------------------------->
                MD ------------------------------------>
                        LG ---------------------------->
                                XL -------------------->
                                        XXL ----------->
 |       |       |       |       |       |
 +-------+-------+-------+-------+-------+--------------
```

Como Bootstrap es *mobile-first*, cada breakpoint aplica **hacia arriba** hasta que otro mayor lo pise.

### Ejemplo: Grilla Responsiva

Combinando varias clases `col-*` en un mismo elemento logramos que la cantidad de columnas por fila cambie automáticamente según la pantalla:

```html
<div class="container">
  <div class="row g-3">
    <!-- 1 por fila en móvil (12), 2 en tablet (6) y 3 en escritorio (4) -->
    <div class="col-12 col-md-6 col-lg-4">
      <div class="p-3 bg-light border">Bloque 1</div>
    </div>
    <div class="col-12 col-md-6 col-lg-4">
      <div class="p-3 bg-light border">Bloque 2</div>
    </div>
    <div class="col-12 col-md-12 col-lg-4">
      <div class="p-3 bg-light border">Bloque 3</div>
    </div>
  </div>
</div>
```

---

## Detalles adicionales

<details>
    <summary>Mostrar u ocultar elementos según el tamaño de pantalla (<code>d-none</code>)</summary>

Las utilidades de [Display (`d-*`)](https://getbootstrap.com/docs/5.3/utilities/display/) también aceptan infijos de breakpoint (`d-sm-block`, `d-md-none`, etc.). Por ejemplo, para mostrar un botón en pantallas grandes y uno más corto en celulares:

```html
<button type="button" class="btn btn-primary d-none d-sm-block">
    Pantalla Grande
</button>

<button type="button" class="btn btn-secondary d-sm-none">
    BTN
</button>
```

</details>

<details>
    <summary>Instalación por CDN vs. Instalación local</summary>

Existen dos formas de incluir los archivos `bootstrap.min.css` y `bootstrap.bundle.min.js`:

- **Por CDN** (la que usamos en los trabajos prácticos): carga los archivos desde un servidor externo. No requiere descargar nada, pero necesita conexión a internet.
- **Instalación local**: consiste en descargar ambos archivos a la carpeta del proyecto y enlazarlos con rutas relativas (`<link href="bootstrap.min.css" rel="stylesheet">`). Funciona sin conexión a internet, pero requiere actualizar los archivos manualmente.

</details>

<details>
    <summary>Framework vs. Librería (ventajas y desventajas)</summary>

Un **framework** proporciona una estructura de trabajo con reglas, convenciones y componentes predefinidos, mientras que una **librería** ofrece funciones o herramientas puntuales sin imponer una estructura general.

![Ilustración comparando la inversión de control entre un framework y una librería](/img/framework-librería.jpg)

La diferencia principal es la **inversión de control**: con una librería nuestro código tiene el control y la llama cuando la necesita; con un framework adaptamos nuestro código a la estructura que el framework define.

- **Ventajas de usar un framework CSS**: ahorra trabajo, resuelve problemas comunes (como las media queries), aplica buenas prácticas y facilita trabajar en equipo con reglas conocidas.
- **Desventajas**: tiene una curva de aprendizaje, abstrae detalles del lenguaje base y puede ser más difícil depurar cuando algo no se comporta como esperamos.

</details>

<details>
    <summary>Compatibilidad de navegadores y otras media queries</summary>

Además del ancho de pantalla (`min-width` / `max-width`), existen media queries para detectar el medio de salida (`@media print` para impresión vs. `screen`), la orientación (`orientation: landscape`), preferencias del usuario (`prefers-color-scheme`) o capacidades del puntero (`hover: none`).

Al usar características modernas de CSS conviene revisar la tabla de compatibilidad con navegadores (por ejemplo, en [la documentación de `@media` en MDN](https://developer.mozilla.org/es/docs/Web/CSS/@media#compatibilidad_con_navegadores)):

![Tabla de Compatibilidad](/img/compatibilidad-media-css.png)

</details>

<details>
    <summary>Otros frameworks CSS</summary>

Bootstrap es solo una de las opciones disponibles dentro del ecosistema CSS:

- **Tailwind CSS** (basado en utilidades) — [sitio oficial](https://tailwindcss.com/)
- **Frameworks "classless"** (sin agregar clases al HTML) — [listado demo](https://dohliam.github.io/dropin-minimal-css/)
- **Bulma** — [sitio oficial](https://bulma.io/)
- **Pure.css** (muy pequeño y modular) — [sitio oficial](https://purecss.io/)
- **NES.CSS** (estilo retro 8-bit) — [sitio oficial](https://nostalgic-css.github.io/NES.css/)
- **LaTeX.css** (estilo documento académico) — [sitio oficial](https://latex.vercel.app/)

</details>

## Referencias

- [MDN — Diseño responsivo](https://developer.mozilla.org/es/docs/Learn/CSS/CSS_layout/Responsive_Design)
- [MDN — Uso de Media Queries](https://developer.mozilla.org/es/docs/Web/CSS/CSS_media_queries/Using_media_queries)
- [Bootstrap 5.3 — Grid system](https://getbootstrap.com/docs/5.3/layout/grid/)
- [Bootstrap 5.3 — Breakpoints](https://getbootstrap.com/docs/5.3/layout/breakpoints/)
