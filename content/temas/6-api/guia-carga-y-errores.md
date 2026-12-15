---
title: "Estados de carga y manejo de errores"
weight: 55
tipo: "guia"
opcional: true
---

Cuando una aplicación consulta una API, la respuesta nunca es instantánea y además puede fallar (por falta de conexión, porque el servidor está caído o porque el recurso pedido no existe).

Esta guía muestra un **modelo reutilizable** para manejar los tres estados de cualquier pedido con `fetch()`: **cargando**, **éxito** y **error**, usando Bootstrap para dar feedback visual claro en la interfaz.

## El ciclo de vida de un pedido

```goat
                  +-----------------------------+
                  | 1. Preparar estado de carga |
                  +--------------+--------------+
                                 |
                                 v
                  +-----------------------------+
                  | 2. Pedido fetch(url)        |
                  +--------------+--------------+
                                 |
                 +---------------+---------------+
                 |                               |
                 v (ok)                          v (error)
     +-----------------------+       +-----------------------+
     | 3a. Mostrar datos     |       | 3b. Mostrar alerta    |
     +-----------+-----------+       +-----------+-----------+
                 |                               |
                 +---------------+---------------+
                                 |
                                 v (finally)
                  +-----------------------------+
                  | 4. Ocultar spinner          |
                  +-----------------------------+
```

## 1. Estructura HTML con Bootstrap

Preparamos tres elementos en el HTML y controlamos cuál se ve usando la clase `d-none` de Bootstrap:

- **Spinner de carga** (`spinner-border`): comienza oculto (`d-none`) y se muestra mientras dura el pedido.
- **Mensaje de error** (`alert alert-danger`): comienza oculto (`d-none`) y se muestra solo si el pedido falla, evitando usar `alert()`.
- **Contenedor de resultado**: donde renderizamos los datos si todo salió bien.

```html
<div id="spinner" class="text-center my-4 d-none">
    <div class="spinner-border text-primary" role="status">
        <span class="visually-hidden">Cargando...</span>
    </div>
</div>

<div id="error" class="alert alert-danger d-none" role="alert"></div>

<div id="resultado"></div>
```

## 2. Modelo de función con `try / catch / finally`

Cada comentario numerado corresponde al paso del diagrama anterior:

```js
async function cargarRecurso(url) {
    const spinner = document.querySelector("#spinner");
    const alertaError = document.querySelector("#error");
    const contenedor = document.querySelector("#resultado");
    const boton = document.querySelector("#btnBuscar");

    // 1. Preparar estado de carga
    spinner.classList.remove("d-none");
    alertaError.classList.add("d-none");
    contenedor.textContent = "";
    boton.disabled = true;

    try {
        // 2. Hacer el pedido y verificar estado HTTP
        const respuesta = await fetch(url);

        if (!respuesta.ok) {
            throw new Error(`No se pudo obtener la información (código ${respuesta.status}).`);
        }

        const datos = await respuesta.json();

        // 3a. Éxito: mostrar datos en el DOM
        renderizar(datos);
    } catch (error) {
        // 3b. Error: mostrar alerta en el DOM
        console.error(error);
        alertaError.textContent = error.message || "Error de conexión. Intentá nuevamente.";
        alertaError.classList.remove("d-none");
    } finally {
        // 4. Finalizar: ocultar spinner y reactivar botón
        spinner.classList.add("d-none");
        boton.disabled = false;
    }
}
```

> **¿Por qué `if (!respuesta.ok) throw ...`?**
>
> `fetch()` solo entra al `catch` si falla la red; si el servidor responde `404` o `500`, debemos lanzar el error manualmente revisando `respuesta.ok`.

## Demo interactiva

Podemos probar el patrón completo en funcionamiento (e inspeccionar el código fuente con `Ctrl + U` o desde DevTools):

[Ver demo: Estados de carga y manejo de errores](/demos/carga-y-errores.html)

## Referencias

- [MDN — Usar la API Fetch (`fetch`)](https://developer.mozilla.org/es/docs/Web/API/Fetch_API/Using_Fetch)
- [MDN — `Response.ok`](https://developer.mozilla.org/es/docs/Web/API/Response/ok)
- [MDN — `try...catch...finally`](https://developer.mozilla.org/es/docs/Web/JavaScript/Reference/Statements/try...catch)
- [MDN — `throw`](https://developer.mozilla.org/es/docs/Web/JavaScript/Reference/Statements/throw)
- [Bootstrap 5.3 — Alerts](https://getbootstrap.com/docs/5.3/components/alerts/)
- [Bootstrap 5.3 — Spinners](https://getbootstrap.com/docs/5.3/components/spinners/)
