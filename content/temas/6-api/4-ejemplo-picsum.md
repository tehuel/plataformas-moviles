---
title: "6.4: Ejemplo de conexión con API"
weight: 40
tipo: "apunte"
opcional: false
---

Un ejemplo mínimo que conecta `fetch()` + `async/await` con el DOM usando la API pública [Lorem Picsum](https://picsum.photos).

## 1. Conocer la respuesta de la API

Al consultar el endpoint de información de una imagen por su `id`:

```bash
https://picsum.photos/id/0/info
```

La API devuelve un objeto JSON con sus datos:

```json
{
    "id": "0",
    "author": "Alejandro Escamilla",
    "width": 5000,
    "height": 3333,
    "url": "https://unsplash.com/photos/yC-Yzbqy7PY",
    "download_url": "https://picsum.photos/id/0/5000/3333"
}
```

## 2. Pedir los datos con `fetch()`

Armamos una función `async` que envía el pedido, espera la respuesta y la convierte de JSON a un objeto de JavaScript:

```js
async function obtenerImagen(id) {
    const respuesta = await fetch(`https://picsum.photos/id/${id}/info`);
    const datos = await respuesta.json();
    console.log(datos); // opcional: ver el objeto en la consola
    return datos;
}
```

## 3. Mostrar el resultado en el DOM

Con los datos recibidos, creamos los elementos y los agregamos al contenedor. Usamos el `id` para pedir la imagen en un tamaño liviano (`600/400`):

```js
function mostrarImagen(datos) {
    const contenedor = document.querySelector("#resultado");
    contenedor.textContent = "";

    const img = document.createElement("img");
    img.src = `https://picsum.photos/id/${datos.id}/600/400`;
    img.alt = `Foto de ${datos.author}`;
    img.className = "img-fluid rounded mb-2";

    const autor = document.createElement("p");
    autor.className = "text-muted";
    autor.textContent = `Autor: ${datos.author}`;

    contenedor.append(img, autor);
}
```

## 4. Conectar con un evento

Al hacer clic en el botón, llamamos a `obtenerImagen()` y pasamos el resultado a `mostrarImagen()`:

```js
document.querySelector("#btnCargar").addEventListener("click", async () => {
    const datos = await obtenerImagen(0);
    mostrarImagen(datos);
});
```

## Demo interactiva

Podemos probar el ejemplo completo en funcionamiento (e inspeccionar el HTML completo con `Ctrl + U`):

[Ver demo: Conexión con API (Lorem Picsum)](/demos/picsum.html)

---

> Para sumar un spinner de carga y mostrar errores en pantalla si el pedido falla, ver la guía [Estados de carga y manejo de errores](/temas/6-api/guia-carga-y-errores/).

## Referencias

- [MDN — Usar la API Fetch](https://developer.mozilla.org/es/docs/Web/API/Fetch_API/Using_Fetch)
- [MDN — Response.json()](https://developer.mozilla.org/es/docs/Web/API/Response/json)
