---
title: "Parámetros en la URL (query params)"
weight: 40
tipo: "guia"
opcional: true
---

Los **Query Params** (también llamados *Search Params*) son parte de la cadena de consulta de una URL y sirven para pasar información adicional al navegar hacia una página web (ver también [2.2: Rutas](/temas/2-html/2-rutas/) y [6.3: Pedidos HTTP y fetch](/temas/6-api/3-pedidos-http/)).

Aparecen al final de la URL después del signo `?` como pares `clave=valor` separados por `&`:

```bash
https://www.ejemplo.com/detalle.html?nombre=Juan&edad=25
```

En ese ejemplo, las claves son `nombre` y `edad`, y sus valores son `"Juan"` y `"25"`.

## Leer parámetros con `URLSearchParams`

El navegador expone la cadena de consulta de la página actual en `window.location.search`. Para leer cada parámetro de forma directa usamos el objeto nativo **`URLSearchParams`** y su método `.get()`:

```js
// Suponiendo la URL: detalle.html?nombre=Juan&edad=25
const params = new URLSearchParams(window.location.search);

const nombre = params.get("nombre"); // "Juan"
const edad = params.get("edad");     // "25" (siempre devuelve string)
const rol = params.get("rol");       // null (si el parámetro no existe)
```

> **Importante:** `.get()` siempre devuelve un `string`, o `null` si el parámetro no está presente en la URL.

## Uso típico en el integrador: listado → detalle

Un caso muy común en una web app es tener una página de listado (`index.html`) y otra de detalle (`detalle.html`) que muestra información ampliada según el elemento elegido:

```goat
.------------.     detalle.html?id=4     .--------------.     fetch (id=4)     .-----.
| index.html |-------------------------->| detalle.html |--------------------->| API |
'------------'                           '--------------'                      '-----'
```

1. **En `index.html`**: cada enlace o tarjeta apunta a `detalle.html` pasando el `id` por query param:

```html
<a href="detalle.html?id=4" class="btn btn-primary">Ver Charmander</a>
```

2. **En `detalle.html`**: leemos el `id` desde la URL, verificamos que exista y pedimos los datos a la API:

```js
const params = new URLSearchParams(window.location.search);
const id = params.get("id");

async function cargarDetalle() {
  if (!id) {
    // Mostrar mensaje si alguien entró a detalle.html sin ?id=...
    document.querySelector("#detalle").textContent = "No se indicó ningún elemento.";
    return;
  }

  const respuesta = await fetch(`https://pokeapi.co/api/v2/pokemon/${id}`);
  if (!respuesta.ok) {
    document.querySelector("#detalle").textContent = "No se encontró el elemento.";
    return;
  }

  const pokemon = await respuesta.json();
  document.querySelector("#titulo").textContent = pokemon.name;
}

cargarDetalle();
```

Una ventaja extra de usar query params es que la URL queda **compartible** y funciona al recargar la página (`F5`) o usar el botón *Atrás* del navegador.

---

## Detalles adicionales

<details>
    <summary>Convertir todos los parámetros a un objeto con <code>Object.fromEntries()</code></summary>

Si necesitamos trabajar con todos los parámetros juntos como un objeto común de JavaScript:

```js
// URL: ?nombre=Juan&edad=25
const params = new URLSearchParams(window.location.search);
const datos = Object.fromEntries(params);

console.log(datos); // { nombre: "Juan", edad: "25" }
```

</details>

<details>
    <summary>Armar query params de forma segura con <code>set()</code> y <code>toString()</code></summary>

Cuando construimos una URL con texto que ingresa el usuario (como una búsqueda con espacios o tildes), conviene armar los parámetros con `URLSearchParams` para que codifique automáticamente los caracteres especiales:

```js
const params = new URLSearchParams();
params.set("busqueda", "café con leche");
params.set("pagina", 2);

const url = `resultados.html?${params.toString()}`;
// "resultados.html?busqueda=caf%C3%A9+con+leche&pagina=2"
```

</details>

---

## Referencias

- [Obtener Search Params desde JavaScript (tehuel.com.ar)](https://tehuel.com.ar/posts/search-params-js/)
- [MDN: `URLSearchParams` (en español)](https://developer.mozilla.org/es/docs/Web/API/URLSearchParams)
- [MDN: `Window.location` (en español)](https://developer.mozilla.org/es/docs/Web/API/Window/location)
