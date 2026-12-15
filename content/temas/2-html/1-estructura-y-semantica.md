---
title: "2.1: Estructura, semántica y accesibilidad"
weight: 10
tipo: "apunte"
opcional: false
---

Un archivo de texto plano no le alcanza al navegador para saber qué parte es un título, qué es un enlace o dónde va una imagen. Para describir la estructura y el significado de una página web usamos **HTML** (*Hypertext Markup Language*, Lenguaje de Marcado de Hipertexto).

La esencia de HTML es el "marcado" de elementos mediante **etiquetas** encerradas entre corchetes angulares (`<>`). Cada etiqueta representa un tipo de contenido o estructura y puede contener **atributos** que aportan información adicional.

## Estructura del documento

La estructura básica de un documento HTML se compone de las siguientes etiquetas:

- `<!DOCTYPE html>`: Indica al navegador que el documento usa HTML5.
- `<html>`: Representa la raíz del documento HTML. Todo el resto desciende de este elemento.
- `<head>`: Provee metadatos del documento (título de la pestaña, codificación, enlaces a hojas de estilo o scripts). No se muestra como contenido visible.
- `<body>`: Contiene todo el contenido visible e interactivo de la página.

```html
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Título del sitio</title>
    <!-- Aquí suele haber enlaces a hojas de estilo o scripts -->
</head>
<body>
    <!-- Aquí se incluye el contenido de la página -->
</body>
</html>
```

> En el ejemplo se puede observar que las etiquetas se *cierran* escribiendo `</etiqueta>`.

## Etiqueta y atributos

Detalle de cada uno de los componentes de una etiqueta HTML:

![Anatomía de una etiqueta HTML: etiqueta de apertura, contenido y etiqueta de cierre](/img/etiqueta-html.png)

Los **atributos** se escriben dentro de la etiqueta de apertura como pares `nombre="valor"` y agregan información específica al elemento:

- `id`: Identificador único del elemento en el documento.
- `class`: Uno o más nombres de clase para agrupar elementos (muy usado en CSS y JS).
- `lang`: Idioma del contenido.
- `src`: Ruta o URL de origen de un recurso (por ejemplo, en `<img>`).
- `alt`: Texto alternativo descriptivo para una imagen (`<img>`).
- `href`: Ruta o URL destino de un enlace (`<a>`).

## Jerarquía en árbol

Las etiquetas HTML se **anidan** unas dentro de otras formando una **estructura de árbol**. Cada elemento tiene una relación de parentesco con los demás:

- **Raíz:** `<html>` es el nodo superior del que desciende todo el documento.
- **Padre e hijo:** un elemento que contiene directamente a otro es su *padre*, y el contenido es su *hijo* (por ejemplo, `<body>` es padre de `<main>`, y `<main>` es padre de `<h1>` y `<p>`).
- **Hermanos:** elementos que comparten el mismo padre (por ejemplo, `<h1>` y `<p>` dentro del mismo `<main>`).

```text
html
├── head
│   └── title
└── body
    ├── header
    │   └── h1
    └── main
        ├── p
        └── img
```

Entender el HTML como un árbol ayuda a estructurar bien el documento y a respetar el anidamiento correcto de las etiquetas.

## Familias de etiquetas

Dentro del `<body>` conviene pensar las etiquetas agrupadas según el rol que cumplen en el documento:

### 1. Estructura y secciones (HTML semántico)
*Semántica* refiere al significado de las palabras. En HTML significa elegir cada etiqueta según qué representa el contenido (y no según cómo se ve), comunicando su rol al navegador, a lectores de pantalla y a buscadores en lugar de usar solo contenedores genéricos:

- `<header>`: Cabecera del documento o de una sección.
- `<nav>`: Bloque principal de enlaces de navegación.
- `<main>`: Contenido principal y único del documento.
- `<section>`: Sección temática dentro del documento.
- `<article>`: Contenido independiente y autocontenido (una noticia, una publicación).
- `<aside>`: Contenido complementario o secundario.
- `<footer>`: Pie de página o de sección.
- `<div>` y `<span>`: Contenedores **genéricos** (sin significado semántico; en bloque y en línea respectivamente). Se usan cuando ninguna etiqueta semántica aplica.

![Comparación entre estructura con etiquetas HTML semánticas y estructura solo con div](/img/semantica.png "HTML semántico / HTML no semántico")

### 2. Texto y encabezados
- `<h1>` a `<h6>`: Encabezados ordenados por jerarquía de importancia (`<h1>` es el título principal).
- `<p>`: Párrafo de texto.
- `<strong>` y `<em>`: Énfasis fuerte (importancia) y énfasis suave en el texto.

### 3. Listas
- `<ul>`: Lista desordenada (con viñetas).
- `<ol>`: Lista ordenada (numerada).
- `<li>`: Cada ítem dentro de una lista (`<ul>` u `<ol>`).

### 4. Enlaces y multimedia
- `<a>`: Enlace o hipervínculo hacia otra página, sección o archivo (`href`).
- `<img>`: Imagen (`src` y `alt`).
- `<figure>` y `<figcaption>`: Agrupa una imagen o recurso ilustrativo junto con su epígrafe.

### 5. Formularios e interacción
- `<form>`: Contenedor de un formulario.
- `<label>`: Etiqueta descriptiva asociada a un control de formulario.
- `<input>`: Campo para recibir datos del usuario (`text`, `email`, `number`, `checkbox`, etc.).
- `<button>`: Botón interactivo.

Para consultar todas las etiquetas disponibles: [Documentación de Referencia de Elementos HTML (MDN)](https://developer.mozilla.org/es/docs/Web/HTML/Element).

### Sitio web de ejemplo

```html
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Título del sitio</title>
</head>
<body>
    <header>
        <h1>Este es un sitio web</h1>
    </header>
    <main>
        <p>Lo escribí yo usando HTML.</p>
        <figure>
            <img src="https://i.pinimg.com/736x/ce/27/da/ce27daa6646f005c7cfb8cfe88ba7f27.jpg" alt="Ilustración sobre HTML">
            <figcaption>Para recordar que <em>HTML</em> <strong>no es un lenguaje de programación</strong>.</figcaption>
        </figure>
    </main>
</body>
</html>
```

## Accesibilidad básica

La accesibilidad web busca que los sitios y aplicaciones puedan ser usados por todas las personas, incluidas aquellas que utilizan lectores de pantalla o navegan únicamente con teclado.

Al escribir HTML incorporamos criterios básicos desde la base:

- **Jerarquía de encabezados:** usar un único `<h1>` principal y respetar el orden lógico (`<h2>`, `<h3>`, etc.) sin saltar niveles solo por tamaño visual.
- **Etiquetas semánticas:** usar `<main>`, `<header>`, `<nav>`, `<footer>` y `<button>` en lugar de abusar de `<div>` o `<span>` interactivos.
- **Texto alternativo en imágenes (`alt`):** describir qué muestra o comunica cada `<img>` relevante (y usar `alt=""` si es puramente decorativa).
- **Formularios etiquetados:** asociar siempre cada control (`<input>`, `<select>`) con su `<label for="...">` correspondiente.
- **Enlaces y botones descriptivos:** evitar textos genéricos como "clic acá" y preferir textos que indiquen qué hace o adónde lleva el enlace.
- **Navegación por teclado y contraste:** asegurarse de que las acciones se puedan recorrer con `Tab` y que el texto sea legible frente al fondo.

## Detalles adicionales

<details>
    <summary>Otras etiquetas semánticas de texto y metadatos</summary>

Además de las familias principales, HTML incluye etiquetas más específicas para marcar tipos particulares de texto:

- `<mark>`: Resalta texto dentro del contenido.
- `<time>`: Representa una fecha u hora, útil para eventos o publicaciones.
- `<address>`: Define información de contacto, como direcciones físicas o electrónicas.
- `<cite>`: Indica la fuente de una cita o referencia.
- `<code>`: Representa fragmentos de código fuente en un documento.
- `<kbd>`: Indica entradas de teclado o comandos del usuario.
- `<samp>`: Representa la salida de un programa o sistema.
- `<abbr>`: Define abreviaciones o acrónimos, permitiendo mostrar su significado completo en el atributo `title`.

</details>

## Referencias

- [MDN — Conceptos básicos de HTML](https://developer.mozilla.org/es/docs/Learn/Getting_started_with_the_web/HTML_basics)
- [MDN — Referencia de elementos HTML](https://developer.mozilla.org/es/docs/Web/HTML/Element)
- [MDN — Tu primer formulario HTML](https://developer.mozilla.org/es/docs/Learn/Forms/Your_first_form)
- [MDN — Accesibilidad web](https://developer.mozilla.org/es/docs/Web/Accessibility)
- [W3C — Pautas WCAG](https://www.w3.org/WAI/standards-guidelines/wcag/es)
