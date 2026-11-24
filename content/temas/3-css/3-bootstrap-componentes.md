---
title: "3.3: Componentes de Bootstrap"
weight: 30
tipo: "apunte"
opcional: false
---

Los componentes de [Bootstrap](https://getbootstrap.com/docs/5.3/components/accordion/) permiten armar interfaces responsivas combinando clases predefinidas sin escribir CSS desde cero.

## Colores semánticos

Los [colores en Bootstrap](https://getbootstrap.com/docs/5.3/utilities/colors/) se nombran según su **significado**, y esos mismos nombres se reutilizan como sufijo en botones, alertas, fondos y bordes:

- `primary` (acción principal) · `secondary` (acción secundaria)
- `success` (éxito) · `danger` (error o peligro) · `warning` (advertencia) · `info` (información)
- `light` (claro) · `dark` (oscuro)

Por ejemplo: `btn-primary`, `alert-danger` o [`text-bg-secondary`](https://getbootstrap.com/docs/5.3/helpers/color-background/).

## Button

Los [botones](https://getbootstrap.com/docs/5.3/components/buttons/) usan la clase base `.btn` combinada con una variante de color (`.btn-primary`, `.btn-outline-secondary`, etc.). Se pueden aplicar tanto a `<button>` como a enlaces `<a>`, y admiten `.active` o `disabled`.

```html
<button type="button" class="btn btn-primary">Guardar</button>
<button type="button" class="btn btn-outline-secondary">Cancelar</button>
<button type="button" class="btn btn-danger" disabled>Eliminar</button>
<a href="#" class="btn btn-link">Enlace</a>
```

## Card

Las [cards](https://getbootstrap.com/docs/5.3/components/card/) agrupan contenido relacionado (imagen, título, texto y botones) dentro de un contenedor flexible. Son muy útiles para mostrar cada elemento de un listado o respuesta de una API:

```html
<div class="card">
  <img class="card-img-top" src="..." alt="Imagen de tarjeta">
  <div class="card-body">
    <h5 class="card-title">Título</h5>
    <p class="card-text">Descripción breve del elemento.</p>
    <a href="#" class="btn btn-primary">Ver más</a>
  </div>
</div>
```

## Navbar

La [barra de navegación](https://getbootstrap.com/docs/5.3/components/navbar/) define la cabecera principal del sitio con su título o logo y enlaces:

```html
<nav class="navbar navbar-expand-md bg-body-tertiary">
  <div class="container">
    <a class="navbar-brand" href="#">Mi Sitio</a>
    <div class="navbar-nav">
      <a class="nav-link active" href="#">Inicio</a>
      <a class="nav-link" href="#">Contacto</a>
    </div>
  </div>
</nav>
```

## Formularios

Los [controles de formulario](https://getbootstrap.com/docs/5.3/forms/overview/) estandarizan campos de texto, etiquetas y selectores. Con [Input group](https://getbootstrap.com/docs/5.3/forms/input-group/) se puede unir un campo y un botón en una sola línea (por ejemplo, para un buscador):

```html
<label for="busqueda" class="form-label">Buscar</label>
<div class="input-group mb-3">
  <input type="text" id="busqueda" class="form-control" placeholder="Nombre...">
  <button class="btn btn-primary" type="submit">Buscar</button>
</div>
```

## Alert y Spinner

Para dar respuesta visual al usuario (por ejemplo, mientras se consulta una API o cuando ocurre un error):

- **[Alert](https://getbootstrap.com/docs/5.3/components/alerts/)**: muestra un mensaje destacado en la página.
- **[Spinner](https://getbootstrap.com/docs/5.3/components/spinners/)**: indica que una operación está cargando.

```html
<div class="alert alert-danger" role="alert">
  No se pudo cargar la información.
</div>

<div class="spinner-border text-primary" role="status">
  <span class="visually-hidden">Cargando...</span>
</div>
```

## Utilidades básicas

Además de componentes, Bootstrap incluye [clases utilitarias](https://getbootstrap.com/docs/5.3/utilities/api/) para ajustes rápidos sin escribir reglas CSS:

- **[Espaciado (`m-*` y `p-*`)](https://getbootstrap.com/docs/5.3/utilities/spacing/)**: `m` (*margin*) o `p` (*padding*), seguido de la dirección opcional (`t` arriba, `b` abajo, `x` horizontal, `y` vertical) y un tamaño de `0` a `5` (por ejemplo: `my-3`, `mb-3`, `p-2`).
- **[Imágenes (`img-fluid`)](https://getbootstrap.com/docs/5.3/content/images/)**: hace que una imagen no desborde su contenedor (`max-width: 100%`).
- **[Texto](https://getbootstrap.com/docs/5.3/utilities/text/)**: alineación y estilo como `text-center` o `fw-bold`.
- **[Visibilidad (`d-none`)](https://getbootstrap.com/docs/5.3/utilities/display/)**: oculta un elemento (muy útil para mostrar u ocultar un spinner o alerta desde JavaScript).

---

## Detalles adicionales

<details>
    <summary>Componentes interactivos y atributos <code>data-bs-*</code> (Carousel, Modal, Collapse)</summary>

Algunos componentes de Bootstrap incluyen comportamiento interactivo (deslizar imágenes, abrir una ventana emergente o desplegar un menú en móvil) que funciona gracias al archivo `bootstrap.bundle.min.js`.

Se configuran directamente en el HTML mediante atributos `data-bs-*`, sin necesidad de escribir JavaScript propio. Por ejemplo, un [Carousel](https://getbootstrap.com/docs/5.3/components/carousel/):

```html
<div class="carousel slide" data-bs-ride="carousel">
  <div class="carousel-inner">
    <div class="carousel-item active">
      <span>Slide 1</span>
    </div>
    <div class="carousel-item">
      <span>Slide 2</span>
    </div>
    <div class="carousel-item">
      <span>Slide 3</span>
    </div>
  </div>
</div>
```

*(Uno de los slides debe tener la clase `.active`, si no el carrusel no será visible).*

Otros componentes que usan `data-bs-*`:
- **[Modal](https://getbootstrap.com/docs/5.3/components/modal/)**: ventana emergente (útil para mostrar el detalle de un ítem).
- **[Collapse](https://getbootstrap.com/docs/5.3/components/collapse/)**: ocultar y desplegar bloques o el menú de la Navbar en pantallas chicas.

</details>

<details>
    <summary>Otros componentes y utilidades en la documentación oficial</summary>

- **[List group](https://getbootstrap.com/docs/5.3/components/list-group/)**: listados estilizados de elementos.
- **[Badge](https://getbootstrap.com/docs/5.3/components/badge/)**: etiquetas pequeñas para contadores o categorías.
- **[Tables](https://getbootstrap.com/docs/5.3/content/tables/)**: estilos para tablas de datos (`.table`, `.table-striped`).
- **[Flex](https://getbootstrap.com/docs/5.3/utilities/flex/)**: utilidades de alineación (`d-flex`, `justify-content-between`, `align-items-center`, `gap-2`).

</details>

## Referencias

- [Bootstrap 5.3 — Documentación oficial](https://getbootstrap.com/docs/5.3/getting-started/introduction/)
- [Bootstrap 5.3 — Componentes](https://getbootstrap.com/docs/5.3/components/buttons/)
- [Bootstrap 5.3 — Utilidades de espaciado](https://getbootstrap.com/docs/5.3/utilities/spacing/)
